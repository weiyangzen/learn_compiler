# Research: sources/linux/drivers/s390/net/ctcm_dbug.h

## Purpose
This header defines the CTCM debug facility interface, debug level constants, debug area names, metadata structure, and convenience macros for text, hex, and device-scoped logging.

## Important APIs/Data Structures
It defines compile-time debug toggles `do_debug`, `do_debug_ccw`, and `do_debug_data`, log levels from `CTC_DBF_ALWAYS` through `CTC_DBF_DEBUG`, `enum ctcm_dbf_names`, and `struct ctcm_dbf_info`. It declares `ctcm_dbf`, `ctcm_register_dbf_views()`, `ctcm_unregister_dbf_views()`, and `ctcm_dbf_longtext()`. Macros include `CTCM_DBF_TEXT`, `CTCM_DBF_HEX`, `CTCM_DBF_TEXT_`, `CTCM_DBF_DEV_NAME`, `MPC_DBF_DEV_NAME`, `CTCMY_DBF_DEV_NAME`, `CTCM_DBF_DEV`, `MPC_DBF_DEV`, and `CTCMY_DBF_DEV`.

## Control Flow
The `strtail()` inline helper returns the last `n` characters of a function name for compact debug prefixes. Macros route messages to CTC or MPC debug areas and select MPC versus CTC formatting through `IS_MPCDEV(dev)` in the `CTCMY_*` variants.

## Dependencies
The header includes `asm/debug.h` and uses `strlen()`, `debug_text_event()`, `debug_event()`, and netdevice-like `dev->name` fields. It expects `IS_MPCDEV()` to be available to callers using the `CTCMY_*` macros.

## Integration Points
This header is included by `ctcm_dbug.c` and by CTCM driver code that wants debug logging. The global debug array is initialized in the C implementation and referenced by macros here.

## Risks
Macros evaluate `dev` and rely on a valid debug handle and valid device pointer. `CTCM_FUNTAIL` casts `__func__` to `char *`, which is harmless for `strlen()` use but stylistically brittle. Conditional MPC macros require `IS_MPCDEV()` to be defined in the including context.

## Test/Build Signals
Compile coverage verifies macro users have the required symbols in scope. Runtime validation requires successful debug view registration and exercising CTC, MPC, and conditional CTCMY logging paths.
