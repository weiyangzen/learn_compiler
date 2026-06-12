# Research: sources/linux/sound/pci/asihpi/hpidebug.h

## Purpose

`hpidebug.h` defines debug levels, logging/assertion macros, debug response/message/data helpers, and the external debug-level variable used throughout ASI HPI backend code.

## Important APIs and Data Structures

- Debug levels range from `HPI_DEBUG_LEVEL_ERROR` through `HPI_DEBUG_LEVEL_VERBOSE`, with `HPI_DEBUG_LEVEL_DEFAULT` set to notice.
- `FILE_LINE` is derived from `SOURCEFILE_NAME` and `__LINE__` when the including file defines `SOURCEFILE_NAME`.
- `HPI_DEBUG_ASSERT()` logs failed expressions.
- `HPI_DEBUG_LOG(level, ...)` conditionally calls `printk()` when the global threshold allows that level.
- `HPI_DEBUG_MESSAGE(level, phm)`, `HPI_DEBUG_RESPONSE(phr)`, and `HPI_DEBUG_DATA(pdata, len)` provide structured debug output.
- Function declarations cover `hpi_debug_init()`, level set/get, message logging, and data dumping.

## Control Flow

All macros are guard-style wrappers. They compare `hpi_debug_level` with a compile-time level token, and only emit logs or call helper functions when enabled. `HPI_DEBUG_RESPONSE()` additionally logs errors at debug level or all responses at verbose level. `HPI_DEBUG_ASSERT()` always checks the expression at runtime and logs when false.

## Dependencies

The header includes `hpi_internal.h` for message and response declarations and relies on kernel logging macros, `__stringify`, and per-level `HPI_DEBUG_FLAG_*` strings supplied by the OS-specific environment through the included headers.

## Integration Points

Every listed backend/common C file that needs diagnostics includes this header. `hpi6000.c`, `hpi6205.c`, `hpicmn.c`, and `hpidspcd.c` define `SOURCEFILE_NAME` before inclusion so their logs carry source context. `hpidebug.c` implements the declared helper functions and owns `hpi_debug_level`.

## Risks

The macros require level tokens such as `ERROR`, `DEBUG`, or `VERBOSE` that concatenate into `HPI_DEBUG_LEVEL_##level` and `HPI_DEBUG_FLAG_##level`; invalid tokens fail at compile time. Because macros evaluate variadic arguments only inside the conditional block, side effects in log arguments only happen when logging is enabled. Debug output may expose message fields that are not meaningful for a given object if callers use `HPI_DEBUG_MESSAGE()` generically.

## Test and Build Signals

Build signals include successful macro expansion in all including files and availability of `HPI_DEBUG_FLAG_*` definitions. Runtime signals include correct filtering by debug level, file/line prefixes when `SOURCEFILE_NAME` is defined, response errors visible at debug level, and verbose data/message helpers invoked only when enabled.
