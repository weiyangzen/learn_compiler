# Research: sources/linux/arch/alpha/include/asm/perf_event.h

## Purpose
Provides Alpha architecture declarations, inline helpers, or constants from `perf_event.h` for in-kernel consumers.

## Important APIs/Data Structures
- Important macros/constants: `__ASM_ALPHA_PERF_EVENT_H`.

## Control Flow
- Macro definitions such as `__ASM_ALPHA_PERF_EVENT_H` steer compile-time selection, calling conventions, or ABI-visible constants.

## Dependencies
- Dependencies are minimal and mostly come from surrounding Alpha and generic kernel headers.

## Integration Points
- Integrated through Alpha kernel code that includes this header, plus generic subsystems expecting arch hooks or constants.

## Risks
- Much of the behavior is compile-time encoded in macros such as `__ASM_ALPHA_PERF_EVENT_H`, so misuse tends to fail indirectly in callers rather than locally.

## Test/Build Signals
- Primary build signal is successful inclusion/compilation in an Alpha kernel configuration; there are no file-local unit tests in the listed source set.
