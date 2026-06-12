# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_stacktrace.h

## Purpose
This header defines the shared stack-trace data model and unwind entry points for sanitizer runtimes. It establishes how traces are stored, printed, and unwound across platforms.

## Important APIs/Data Structures
`StackTrace` holds `trace`, `size`, and `tag`, with printing helpers and PC-adjustment methods. `BufferedStackTrace` owns a `trace_buffer`, records an optional `top_frame_bp`, and exposes `Init`, `Unwind`, `Reset`, and private unwind helpers; the file also defines capability macros such as `SANITIZER_CAN_FAST_UNWIND` and `SANITIZER_CAN_SLOW_UNWIND`.

## Control Flow
The inline `Unwind` wrappers choose whether to do any work at all for very small `max_depth` and then dispatch to runtime-specific implementations. The header also encodes previous-instruction PC computation inline so call sites do not accidentally insert themselves into captured stacks.

## Dependencies
It depends on common sanitizer integer/platform definitions. The macros at the bottom also assume compiler support for current-frame and caller-PC intrinsics or assembly.

## Integration Points
Every stack-capturing path in the sanitizers depends on this contract, and stack-depot code stores exactly these traces. Printing methods are implemented in `sanitizer_stacktrace_libcdep.cpp`, linking trace capture to symbolization and report formatting.

## Risks
Capability macros intentionally disable slow unwind on Apple and some other targets, so callers must honor `WillUseFastUnwind`. The exposed macros for current/caller PC are powerful but easy to misuse if a caller does not understand whether the current or previous frame should be at the top.

## Test/Build Signals
Architecture-specific compile coverage matters because the header inlines instruction-size logic. Runtime tests should verify tag preservation, unwind-depth edge cases, and the frame-validity predicate across supported ABIs.
