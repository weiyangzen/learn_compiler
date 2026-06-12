# Research: sources/linux/drivers/s390/char/sclp_cmd.c

## Purpose
Implements synchronous SCLP command helpers for CPU core and channel-path information/reconfiguration.

## Important APIs/Data Structures
Defines SCCBs for CPU configure, channel-path configure, and channel-path information. Public APIs include `sclp_sync_request()`, `sclp_sync_request_timeout()`, `_sclp_get_core_info()`, `sclp_core_configure()`, `sclp_core_deconfigure()`, `sclp_chp_configure()`, `sclp_chp_deconfigure()`, and `sclp_chp_read_info()`.

## Control Flow
`sclp_sync_request_timeout()` allocates a `sclp_req`, attaches a completion callback, queues it, waits, and maps non-done status to `-EIO`. Core info reads allocate a normal or extended CPU info SCCB based on facility 140 and fill `sclp_core_info`. Configure helpers allocate SCCBs, submit command words with encoded target IDs, and validate response codes.

## Dependencies
Depends on SCLP core request queue, completions, s390 SCLP/chpid/core-info ABI, facility detection, and DMA-capable allocations.

## Integration Points
Used by CPU hotplug and channel-path management code. Also supplies a generic sync wrapper consumed by many sibling SCLP files.

## Risks
Synchronous waits can block until SCLP completion. Facility checks must match early-detected `sclp.facilities`. Response-code handling is command-specific and can misclassify newer firmware codes.

## Test/Build Signals
Build requires asm SCLP structures and channel-path IDs. Runtime signals include successful CPU info reads, configure/deconfigure response codes, and warning logs on SCLP response failures.
