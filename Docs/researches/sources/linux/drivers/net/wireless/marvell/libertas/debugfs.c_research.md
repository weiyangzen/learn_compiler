# Research: sources/linux/drivers/net/wireless/marvell/libertas/debugfs.c

## Purpose
This file implements Libertas debugfs support. It exposes per-device information, sleep parameters, host sleep control, event subscription thresholds, MAC/BBP/RF register access, and optional debug-variable access when `PROC_DEBUG` is enabled.

## Important APIs/Data Structures
Public lifecycle APIs are `lbs_debugfs_init()`, `lbs_debugfs_remove()`, `lbs_debugfs_init_one()`, and `lbs_debugfs_remove_one()`. Static file tables describe regular files, subscribed event files, and register files. Important helpers include threshold read/write functions, `lbs_tlv_find()`, register read/write handlers, and optional `struct debug_data` entries.

## Control Flow
Global init creates `lbs_wireless`. Per-device init creates `<netdev>/`, `subscribed_events/`, and `registers/` directories, then adds files with private data pointing at `struct lbs_private`. File reads allocate a page, query driver or firmware state, format text, and copy to userspace. Writes parse userspace text with `sscanf()` or `simple_strtoul()`, then issue firmware commands or update offsets.

## Dependencies
It depends on Linux debugfs, user-copy helpers, command APIs from `cmd.h`, shared private state from `decl.h`/`dev.h`, and TLV/command definitions from firmware headers. Optional debug entry support depends on `PROC_DEBUG` from `CONFIG_LIBERTAS_DEBUG`.

## Integration Points
`debugfs.c` uses command helpers for sleep parameters, host sleep, subscribe-event thresholds, and MAC/BBP/RF register access. Main device lifecycle calls the init/remove hooks. Firmware events configured here are later reported through `cmdresp.c`.

## Risks
Debugfs write paths can directly change firmware registers and event thresholds, so permissions matter. File operations rely on `priv` lifetime. The optional debug path mutates static `items[].addr` by adding `priv`, which is only suitable for the expected single initialization pattern. Input parsing is simple and returns `-EINVAL`/`-EFAULT` on malformed text.

## Test/Build Signals
Signals include debugfs directory creation/removal, `info` showing connection state and region, sleep parameter get/set commands succeeding, host sleep activation respecting WoL criteria, threshold files round-tripping event masks, and register read/write files issuing the right command types.
