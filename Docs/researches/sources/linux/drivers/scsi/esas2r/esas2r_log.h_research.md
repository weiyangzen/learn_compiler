# Research: sources/linux/drivers/scsi/esas2r/esas2r_log.h

## Purpose

`esas2r_log.h` declares the ESAS2R logging interface and compile-time debug/trace macros. It centralizes driver log levels, default verbosity selection, formatted logging prototypes, hexdump logging, and optional tracing/bugcheck behavior.

## Important APIs and Data Structures

The log-level enum defines `ESAS2R_LOG_NONE`, `ESAS2R_LOG_CRIT`, `ESAS2R_LOG_WARN`, `ESAS2R_LOG_INFO`, `ESAS2R_LOG_DEBG`, `ESAS2R_LOG_TRCE`, and `ESAS2R_LOG_DFLT`. `ESAS2R_LOG_DFLT` becomes trace level when `ESAS2R_TRACE` is enabled and warning level otherwise.

Declared functions are `esas2r_log`, `esas2r_log_dev`, and `esas2r_log_hexdump`. Debug macros are `esas2r_debug` and `esas2r_hdebug`; trace macros are `esas2r_bugon`, `esas2r_trace_enter`, `esas2r_trace_exit`, and `esas2r_trace`.

## Control Flow

When `ESAS2R_DEBUG` is defined, `esas2r_debug` and `esas2r_hdebug` call `esas2r_log` at debug level. Otherwise they compile to empty statements.

When `ESAS2R_TRACE` is defined, trace macros emit trace-level messages with function, file, and line context. `esas2r_bugon` additionally logs a trace message, dumps the stack, and calls `BUG()`. Without `ESAS2R_TRACE`, these macros compile away.

The header itself has no runtime flow beyond macro expansion; runtime gating is implemented by `esas2r_log.c`.

## Dependencies

The header forward-declares `struct device` and relies on kernel `__printf`, `dump_stack`, and `BUG` definitions being visible through the including ESAS2R header stack. It also depends on driver constants such as `ESAS2R_DRVR_NAME` only indirectly through call sites and `esas2r_log.c`.

## Integration Points

Every ESAS2R source can include this header through `esas2r.h` and use one consistent logging vocabulary. The optional debug/trace macros are integration points for build-time diagnostic variants: normal builds remove most debug overhead, while trace builds can add entry/exit and assertion-like behavior.

`esas2r_log_dev` is the device-aware API used by PCI/SCSI probe and remove paths, while `esas2r_log_hexdump` is used by asynchronous firmware event reporting.

## Risks

`esas2r_bugon` becomes a real kernel `BUG()` only in trace builds. Code that assumes it always stops execution can behave differently in normal builds where it compiles to nothing.

Debug and trace arguments are not evaluated when their macros are disabled. Any call-site expression with side effects would disappear in non-debug builds.

The default log level changes when `ESAS2R_TRACE` is defined, which can substantially increase log volume and performance overhead.

## Test and Build Signals

Build signals include successful compilation with and without `ESAS2R_DEBUG` and `ESAS2R_TRACE`, correct `__printf` checking on variadic prototypes, and no macro name collisions.

Runtime signals for diagnostic builds include debug messages emitted through `esas2r_debug`, trace entry/exit messages including source context, and stack dumps from `esas2r_bugon` only when trace support is intentionally enabled.
