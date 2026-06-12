# Research: sources/gcc/libsanitizer/ubsan/ubsan_diag_standalone.cpp

## Purpose
Supplies standalone UBSan-only implementations of stack unwinding and `__sanitizer_print_stack_trace` when no other sanitizer runtime is providing them.

## Important APIs/Data Structures
- Key APIs/symbols: `UnwindImpl`, `__sanitizer_print_stack_trace`.
- Build/feature gates: `SANITIZER_INTERFACE_ATTRIBUTE`.

## Control Flow
The file wires `BufferedStackTrace::UnwindImpl` to UBSan’s notion of thread stack bounds and exposes a C interface that unwinds and prints the current stack on demand.

## Dependencies
Visible source dependencies: `"ubsan_platform.h"`, `"ubsan_diag.h"`. Important compile/runtime gates: `CAN_SANITIZE_UB`, `SANITIZER_INTERFACE_ATTRIBUTE`.

## Integration Points
It complements `ubsan_diag.cpp` and is relevant when UBSan is linked as the primary sanitizer rather than as a plugin under ASan or another parent tool.

## Risks
The implementation is intentionally small, but if it diverges from the shared unwinder expectations UBSan stack traces will be truncated or invalid only in standalone mode, which can be easy to miss.

## Test/Build Signals
The signal is mostly mode-specific: standalone UBSan builds and tests that ask for stack traces must succeed without depending on another sanitizer providing unwind hooks.
