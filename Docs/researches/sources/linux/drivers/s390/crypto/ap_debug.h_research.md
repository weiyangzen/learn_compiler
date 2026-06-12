# Research: sources/linux/drivers/s390/crypto/ap_debug.h

## Purpose
`ap_debug.h` defines the AP bus debug feature interface and convenience macros for consistent s390 debug output.

## Important APIs/Data Structures
The header defines debug levels `DBF_ERR`, `DBF_WARN`, `DBF_INFO`, and `DBF_DEBUG`, helpers `RC2ERR()` and `RC2WARN()`, `AP_DBF_MAX_SPRINTF_ARGS`, and macros `AP_DBF()`, `AP_DBF_ERR()`, `AP_DBF_WARN()`, and `AP_DBF_INFO()`. It declares external `debug_info_t *ap_dbf_info`.

## Control Flow
There is no runtime control flow in the header. Call sites invoke macros, which expand to `debug_sprintf_event()` using the shared debug feature registered by `ap_bus.c`.

## Dependencies
It depends on s390 `asm/debug.h`.

## Integration Points
`ap_bus.c` registers/unregisters `ap_dbf_info`. `ap_queue.c` and other AP code use the macros for state-machine, scan, and error diagnostics.

## Risks
All macros assume `ap_dbf_info` has been initialized before use. Format strings and argument counts must respect the registered debug buffer argument capacity.

## Test/Build Signals
Build signals include successful macro expansion in AP bus and queue code. Runtime signals include AP messages appearing in the s390 debug feature with expected levels.
