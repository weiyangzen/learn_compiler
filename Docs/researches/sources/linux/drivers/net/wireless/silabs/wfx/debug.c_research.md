# Research: sources/linux/drivers/net/wireless/silabs/wfx/debug.c

## Purpose
`debug.c` implements WFX debugfs files and tracepoint symbol helpers for HIF messages, MIBs, registers, counters, RX stats, TX power loop info, PDS injection, and raw HIF command testing.

## Important APIs/Data Structures
Public functions are `wfx_debug_init()`, `wfx_get_hif_name()`, `wfx_get_mib_name()`, and `wfx_get_reg_name()`. `struct dbgfs_hif_msg` stores per-open raw HIF command context, completion, reply buffer, and return status.

## Control Flow
`wfx_debug_init()` creates files under the wiphy debugfs directory. Read handlers query firmware counters/MIB-backed stats or cached generic-indication stats. Write handlers copy user data for PDS or raw HIF messages and send them through `wfx_send_pds()` or `wfx_cmd_send()`.

## Dependencies
It depends on debugfs, seq_file, trace definitions, HIF/MIB helpers, `wfx_send_pds()`, and driver stats locks.

## Integration Points
This file is the primary diagnostics surface for runtime firmware counters and manual command/PDS injection.

## Risks
Raw HIF debugfs access can send arbitrary firmware commands and must remain debug-only. Reply lengths are caller-known, so users can misread partial data. Stats reads must hold the appropriate mutexes.

## Test/Build Signals
Signals include tracepoint compilation, debugfs file creation, readable counters/stats, successful PDS write testing, and no lockdep warnings while reading stats during traffic.
