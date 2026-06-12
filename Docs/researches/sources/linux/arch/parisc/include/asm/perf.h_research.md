# Research: sources/linux/arch/parisc/include/asm/perf.h

## Purpose
Architecture header that defines PARISC userspace perf driver ioctl ABI and event selector constants.

## Important APIs/Data Structures
Important macros/constants: `PA_PERF_ON`, `PA_PERF_OFF`, `PA_PERF_VERSION`, `PA_PERF_DEV`, `PA_PERF_MINOR`, `UNKNOWN_INTF`, `ONYX_INTF`, `CUDA_INTF`, `CPI`, `BUSUTIL`.

## Control Flow
Most logic is compile-time: macros, inline helpers, and declarations are selected by preprocessor guards and then inlined into callers.

## Dependencies
Dependencies are intentionally minimal and mostly come from whichever source file includes this header.

## Integration Points
Integrated by inclusion from PARISC platform code and generic kernel subsystems that need architecture-specific types, constants, or inline helpers.

## Risks
Because this is a shared architecture header, small macro or layout changes have wide blast radius across callers.

## Test/Build Signals
Signals are mostly indirect: successful inclusion in full-kernel builds and behavior of the subsystems that consume the declarations here.
