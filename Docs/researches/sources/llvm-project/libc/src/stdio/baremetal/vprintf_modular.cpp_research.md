# Research: sources/llvm-project/libc/src/stdio/baremetal/vprintf_modular.cpp

## Purpose
This file implements the baremetal modular `vprintf_modular` formatted-output entrypoint, forwarding formatting work to `vfprintf_internal` for stdout.

## Important APIs/Data Structures
- Uses `internal::ArgList` for varargs or incoming `va_list` handling.
- Calls `vfprintf_internal`, with `<true>` for modular printf paths when enabled or explicit.
- Default-output variants use the global `stdout` stream.
- Non-modular public variants emit a relocation marker under `LIBC_COPT_PRINTF_MODULAR` to pull in float support.

## Control Flow
Varargs functions start a `va_list`, wrap it in `ArgList`, end the raw list, and call the internal formatter. `v*` variants wrap the supplied `va_list` directly. The return value from `vfprintf_internal` is propagated.

## Dependencies
It depends on the public printf/fprintf/vprintf header, `arg_list`, common/config macros, baremetal `vfprintf_internal.h`, and `stdout` for default-output variants.

## Integration Points
These files are the public formatted-output surface for baremetal stdio. They connect C varargs entrypoints to the shared printf core via the baremetal stream writer hook.

## Risks
Varargs handling must preserve ABI correctness. Modular and non-modular variants must stay aligned with CMake source selection and symbol declarations. Errors are mapped inside `vfprintf_internal`, so callers depend on that shared helper for errno behavior.

## Test/Build Signals
Tests should cover literal output, integer/string formatting, modular printf builds, float-module linkage when configured, write failures, and return-value overflow behavior through the internal helper.
