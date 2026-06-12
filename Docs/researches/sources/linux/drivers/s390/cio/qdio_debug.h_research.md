# Research: sources/linux/drivers/s390/cio/qdio_debug.h

## Purpose
`qdio_debug.h` declares QDIO debug feature globals and provides logging macros used across QDIO setup, main, and thin-interrupt code.

## Important APIs and Data Structures
- Declares `qdio_dbf_setup` and `qdio_dbf_error`.
- Defines `QDIO_DBF_LEN` and macros `DBF_EVENT`, `DBF_HEX`, `DBF_ERROR`, `DBF_ERROR_HEX`, `DBF_DEV_EVENT`, and `DBF_DEV_HEX`.
- Declares debug lifecycle and per-device setup APIs implemented in `qdio_debug.c`.

## Control Flow
- Logging macros format short strings into fixed-size buffers and emit text or hex events to s390 debug areas.
- Device-specific macros guard against missing `dev->debug_area`.

## Dependencies
- Depends on s390 `debug_info_t` and QDIO type declarations from including C files.
- Requires `qdio_debug_init()` to initialize global debug areas before macros are useful.

## Integration Points
- Used by all QDIO implementation files for diagnostics.
- Device-level DBF output follows `struct qdio_irq` instances across allocation, establish, queue processing, and shutdown.

## Risks
- Macros use `snprintf(debug_buffer, QDIO_DBF_LEN, text)` style formatting; callers must provide literal-compatible format strings and matching arguments where applicable.
- Fixed 32-byte buffers truncate longer messages.
- Logging should not assume `debug_area` is present after shutdown or allocation failure.

## Test/Build Signals
- Build catches macro format misuse in many QDIO call sites.
- Runtime validation is visible in s390 debug feature logs and debugfs state files.
