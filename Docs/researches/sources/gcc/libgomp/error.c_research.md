# Research: sources/gcc/libgomp/error.c

## Purpose
`error.c` centralizes `libgomp` diagnostics. It provides debug logging, non-fatal error reporting, and fatal termination paths for runtime failures and OpenMP `error` directives.

## Important APIs/Data Structures
- Debug helpers: `gomp_vdebug`, `gomp_debug`.
- Error helpers: `gomp_verror`, `gomp_error`.
- Fatal helpers: `gomp_vfatal`, `gomp_fatal`.
- ABI-facing handlers: `GOMP_warning` and `GOMP_error`.
- Uses the global flag `gomp_debug_var` to gate debug output.

## Control Flow
- `gomp_vdebug` writes formatted debug output to `stderr` only when `gomp_debug_var` is enabled.
- `gomp_error`/`gomp_verror` prepend a `libgomp:` prefix and emit a newline-terminated diagnostic without aborting.
- `gomp_fatal`/`gomp_vfatal` reuse the same formatting path and terminate with `exit(EXIT_FAILURE)`.
- `GOMP_warning` and `GOMP_error` implement OpenMP `error` directive behavior:
  - if `msglen == (size_t)-1`, they treat the message as a NUL-terminated string,
  - otherwise they write the exact byte sequence with `fwrite`,
  - `GOMP_error` always terminates after printing.

## Dependencies
- Depends on `libgomp.h` for the debug flag declaration and external prototypes.
- Uses standard varargs and stdio/stdlib facilities only.

## Integration Points
- Used throughout the runtime for consistent diagnostics.
- The plugin bridge in `libgomp-plugin.c` forwards plugin diagnostics into these routines.
- `GOMP_warning` and `GOMP_error` are part of the external `GOMP_*` ABI surface.

## Risks
- Diagnostics assume `stderr` is safe and available in contexts where the runtime cannot return an error code.
- Fatal paths unconditionally terminate the process, which is correct for some ABI contracts but unforgiving if misused.
- The distinction between counted messages and C strings in `GOMP_warning`/`GOMP_error` is easy to misuse if callers pass inconsistent length conventions.

## Test/Build Signals
- No compile-time feature branching beyond normal libc availability.
- Runtime behavior is easy to exercise through `GOMP_DEBUG`, plugin diagnostics, and OpenMP `error` directive tests.
- This file is one of the main observation points when environment parsing or offload initialization fails.
