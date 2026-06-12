# Research: sources/llvm-project/compiler-rt/lib/xray/xray_tsc.h

## Purpose
Selects the target-specific timestamp-counter implementation for XRay, falling back to emulated nanosecond ticks on architectures without a user-mode TSC.

## Important APIs/Data Structures
- Includes/imports: "sanitizer_common/sanitizer_common.h", <zircon/syscalls.h>, "xray_x86_64.inc", "xray_powerpc64.inc", "sanitizer_common/sanitizer_common.h", "sanitizer_common/sanitizer_internal_defs.h", "xray_defs.h", <cerrno> (16 total)
- Primary declarations/symbols: probeRequiredCPUFeatures, readTSC, getTSCFrequency, probeRequiredCPUFeatures, readTSC, getTSCFrequency, probeRequiredCPUFeatures, readTSC, getTSCFrequency
- readTSC(uint8_t &CPU), getTSCFrequency(), and probeRequiredCPUFeatures() are the timing-facing APIs.
- NanosecondsPerSecond is the shared frequency constant for emulated timestamp counters.

## Control Flow
- Control flow is defined by declarations and helper routines in this file and by callers elsewhere in compiler-rt.
- Preprocessor target selection includes the native x86_64/powerpc64 implementation or an emulated clock_gettime path for other supported architectures.
- readTSC() returns a monotonic-ish tick value and writes a CPU identifier, usually zero for emulated implementations.

## Dependencies
- Direct includes/imports: "sanitizer_common/sanitizer_common.h", <zircon/syscalls.h>, "xray_x86_64.inc", "xray_powerpc64.inc", "sanitizer_common/sanitizer_common.h", "sanitizer_common/sanitizer_internal_defs.h", "xray_defs.h", <cerrno>, <cstdint>, <time.h> (16 total)
- Depends on XRay runtime globals, sanitizer_common support, target ABI conventions, and compiler-emitted sled layouts.
- Assembly files are target-specific and integrate with builtins/sanitizer assembly macro headers where included.

## Integration Points
- Integrated into compiler-rt XRay runtime builds for supported targets.
- Called from compiler-inserted instrumentation sleds or from XRay runtime components that manage logging, timing, or patching.

## Risks
- Runtime utility code runs inside instrumentation paths and should avoid allocation, blocking, or instrumentation recursion where marked.
- Platform-specific branches can diverge in logging behavior and error handling.

## Test/Build Signals
- Build signal is compiler-rt XRay runtime compilation on target configurations that include this architecture or utility.
