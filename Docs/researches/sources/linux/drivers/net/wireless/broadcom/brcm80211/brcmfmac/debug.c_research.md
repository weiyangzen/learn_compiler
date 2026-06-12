# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/debug.c

## Purpose
Implements debugfs helpers and firmware memory coredump capture for brcmfmac debug builds.

## Important APIs/data structures
`brcmf_debug_create_memdump` allocates a dump buffer, copies optional event data, appends device RAM via bus callbacks, and submits it with `dev_coredumpv`. `brcmf_debugfs_get_devdir` returns the wiphy debugfs directory. `brcmf_debugfs_add_entry` creates device-managed seqfile debugfs entries.

## Control flow
Core or event paths request a coredump after firmware watchdog/crash events. Debugfs entries are added after wiphy/debugfs setup during bus-started initialization.

## Dependencies
Uses Linux debugfs, devcoredump, netdevice, module APIs, `brcmu_wifi.h`, `brcmu_utils.h`, and brcmf `core.h`, `bus.h`, `fweh.h`, `debug.h`.

## Integration points
`core.c` calls coredump helpers for PSM watchdog and firmware crash. Feature, protocol, bus, and revinfo code use debugfs helpers to expose diagnostics under the wiphy directory.

## Risks
Coredump size is `event-data + ramsize`; allocation can fail on large RAM or low memory. Bus memory dump callbacks must be safe after firmware crash. Debugfs helper warns if wiphy debugfs is not registered.

## Test/build signals
Enabled only when `DEBUG` declarations are active through `debug.h`. Runtime signals are debugfs files under the wireless phy and devcoredump entries after induced firmware crash/watchdog.
