# PoE 2 Memory Guard for Path of Exile 2 on Windows 11

PoE 2 Memory Guard is a PowerShell tool for high RAM usage in Path of Exile 2 (PoE2). It monitors the game's memory use and automatically trims its working set when it reaches a configurable threshold. Microsoft Sysinternals RAMMap is optional for clearing the Windows standby list under system-wide memory pressure.

[Download the latest Windows release](https://github.com/wuttisakku/poe2-memory-guard/releases/latest) · [Changelog](CHANGELOG.md)

> Working-set trimming can temporarily lower the amount of RAM Windows keeps resident for the game. It does not fix an underlying memory leak, and the game may briefly stutter as Windows reloads required data.

## Download and run on Windows 11

1. Download `PoE2-Memory-Guard-v*.zip` from the [latest release assets](https://github.com/wuttisakku/poe2-memory-guard/releases/latest) and extract it.
2. Double-click `PoE2MemoryGuard.cmd` and leave the window open while playing. You can start the guard before or after the game.
3. Press `Ctrl+C` or close the window to stop it.

![PoE 2 Memory Guard log showing the Path of Exile 2 working set before and after a trim](docs/memory-guard-demo.png)

*Example trim from 24,208 MB to 959 MB of resident memory.*

## How PoE 2 memory trimming works

- Checks for processes whose names begin with `PathOfExile` every 15 seconds.
- At 8 GB of PoE working-set usage, PowerShell calls the Windows `EmptyWorkingSet` API for the PoE process only.
- RAMMap mode is disabled by default, so normal operation affects only the PoE process.
- When explicitly enabled, RAMMap purges the system-wide standby list at 90% total memory usage.
- Each operation has a 2-minute cooldown. PoE trimming and standby-list purging use independent cooldowns.
- On launch, the guard checks the latest GitHub release and updates itself when a newer ZIP is available.
- The guard can be started before the game and will wait until a matching process appears.

## Configuration and optional RAMMap support

The default `config.json` uses only `EmptyWorkingSet` on the PoE process. To enable the optional system-wide standby-list purge, change `EnableRAMMap` to `true`. On the next launch, the launcher downloads RAMMap directly from Microsoft Sysinternals, verifies its Microsoft digital signature, and stores it under `Tools\RAMMap`.

```json
{
  "EnableAutoUpdate": true,
  "EnableRAMMap": false,
  "CheckEverySeconds": 15,
  "TrimWhenWorkingSetMB": 8192,
  "TrimCooldownMinutes": 2,
  "PurgeStandbyWhenMemoryUsedPercent": 90
}
```

### Custom settings

Open PowerShell in this folder and run, for example:

```powershell
.\PoE2-Memory-Guard.ps1 -TrimWhenWorkingSetMB 12000 -CheckEverySeconds 30 -TrimCooldownMinutes 15
```

Perform one immediate trim for testing:

```powershell
.\PoE2-Memory-Guard.ps1 -TrimImmediately -Once
```

Use a different RAMMap location or system-memory threshold:

```powershell
.\PoE2-Memory-Guard.ps1 -StandbyToolPath "C:\Tools\RAMMap64.exe" -PurgeStandbyWhenMemoryUsedPercent 90
```

### Notes

- Trimming at 8 GB affects only the PoE process, not other applications.
- Standby-list purging affects the Windows system cache; it does not trim every application's working set.
- Auto-update downloads the latest release ZIP from GitHub and preserves your existing `config.json` values.
- If Windows blocks the launcher or RAMMap mode needs extra permission, right-click `PoE2MemoryGuard.cmd` and select **Run as administrator**.
- It is normal for PoE's working set to increase again after trimming.
- Restarting the game remains a more complete way to reclaim memory retained by a leak.
