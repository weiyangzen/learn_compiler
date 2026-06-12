# Research: sources/linux/include/linux/mtd/pfow.h

## Purpose
Defines LPDDR Persistent Flash Over Write-buffer query/command offsets, command codes, device status bits, and a helper for issuing PFOW commands through a map interface.

## Important APIs/data structures
Macros define PFOW query string offsets, manufacturer/device ID, program buffer offset/size, command/data/address/count/execute registers, suspend/clear/status offsets, LPDDR commands, execute/suspend bits, DSR status/error masks, and `DSR_ERR`. `send_pfow_command()` writes command, data, address, count, and execute fields using `map_write()` and `CMD()` conversion.

Local declaration scan: 42 macros, 0 struct declarations, 0 enum declarations. Notable declarations include no named local structs or enums detected by the simple scan.

## Control flow
LPDDR flash code builds map words for command fields, writes PFOW command registers in order, triggers execution, then polls `PFOW_DSR` for ready/error/suspend/protect status.

## Dependencies
Includes `linux/mtd/map.h`; `send_pfow_command()` depends on `map_word`, `map_write()`, and LPDDR command construction from related code. Direct include scan: `<linux/mtd/qinfo.h>`.

## Integration points
Used by LPDDR/PFOW map-based flash command-set drivers to implement program, erase, lock, OTP, query, suspend, and resume operations through MTD.

## Risks
Command register ordering matters. DSR bits include read/clear semantics, so status handling must not drop errors. Address/count low/high fields must be split consistently with device expectations.

## Test/build signals
Build signals are LPDDR command-set driver compilation. Runtime signals include successful query string reads, program-buffer size detection, DSR ready polling, and correct program/erase/lock operations.
