# Research: sources/linux/arch/x86/boot/compressed/error.c

## Purpose
This file centralizes fatal and warning reporting for the compressed x86 boot environment and, when EFI stub support is enabled, provides a small formatted `panic()` helper.

## Important APIs/Data Structures
- Exported functions: `warn(const char *m)`, `error(char *m)`, and `panic(const char *fmt, ...)`.
- `panic()` uses a fixed 1024-byte static buffer and `vsnprintf()`.

## Control Flow
- `warn()` prints blank lines around the message through `error_putstr()`.
- `error()` emits the warning-formatted message, appends `" -- System halted"`, and then halts forever with `hlt`.
- Under `CONFIG_EFI_STUB`, `panic()` formats a string, strips a trailing newline, and delegates to `error()`.

## Dependencies
- Depends on `misc.h` for output helpers and `error.h` for declarations.
- `panic()` additionally relies on `vsnprintf()` supplied by the EFI libstub environment.

## Integration Points
- Many compressed boot files call `warn()`, `error()`, or `panic()` for unrecoverable early-boot problems.
- `mem.c` uses `panic()` for TDX acceptance failure and `error()` for unsupported acceptance environments.

## Risks
- `error()` never returns, so any caller must treat it as terminal.
- The formatting buffer in `panic()` is fixed-size; truncation is acceptable here but should remain intentional.
- Because this is part of the decompressor environment, output-path regressions can remove the only visible diagnostics during boot failure.

## Test/Build Signals
- Build signal is successful linking of common diagnostic calls across the compressed boot objects.
- Runtime signal is visible warning/error output and deterministic halt behavior on induced early-boot failures.
