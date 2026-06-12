# Research: sources/linux/drivers/s390/crypto/zcrypt_debug.h

## Purpose
This header centralizes zcrypt debug feature levels and logging macros built on the s390 debug facility.

## Important APIs/Data Structures
It defines debug levels `DBF_ERR`, `DBF_WARN`, `DBF_INFO`, and `DBF_DEBUG`, maps return codes through `RC2ERR()` and `RC2WARN()`, and wraps `debug_sprintf_event()` as `ZCRYPT_DBF()`, `ZCRYPT_DBF_ERR()`, `ZCRYPT_DBF_WARN()`, and `ZCRYPT_DBF_INFO()`. It declares the global `debug_info_t *zcrypt_dbf_info` and lifecycle functions `zcrypt_debug_init()` and `zcrypt_debug_exit()`.

## Control Flow
There is no ordinary function body here, but macro expansion routes debug calls to `debug_sprintf_event()` with a shared zcrypt debug handle and an appropriate level.

## Dependencies
The header includes `asm/debug.h`, so it depends on the s390 debug feature API and `debug_info_t`.

## Integration Points
All listed zcrypt crypto files use these macros for diagnostics around adapter errors, queue state changes, and request conversion failures. The debug handle must be initialized by zcrypt debug setup before meaningful logging occurs.

## Risks
Variadic macro users must pass arguments compatible with `debug_sprintf_event()`. `ZCRYPT_DBF_MAX_SPRINTF_ARGS` documents an argument-count expectation but the macros do not enforce it locally.

## Test/Build Signals
Compile checks confirm macro syntax and the presence of `debug_sprintf_event()`. Runtime validation requires debug facility initialization and inspection of emitted zcrypt debug records.
