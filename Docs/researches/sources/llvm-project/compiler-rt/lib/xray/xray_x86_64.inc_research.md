# Research: sources/llvm-project/compiler-rt/lib/xray/xray_x86_64.inc

## Purpose
Provides the inline x86_64 readTSC implementation based on rdtscp plus declarations for frequency and feature probing.

## Important APIs/Data Structures
- Includes/imports: <cstdint>, "sanitizer_common/sanitizer_internal_defs.h", "xray_defs.h"
- Primary declarations/symbols: readTSC, getTSCFrequency, probeRequiredCPUFeatures
- readTSC(uint8_t &CPU), getTSCFrequency(), and probeRequiredCPUFeatures() are the timing-facing APIs.
- NanosecondsPerSecond is the shared frequency constant for emulated timestamp counters.

## Control Flow
- Control flow is defined by declarations and helper routines in this file and by callers elsewhere in compiler-rt.

## Dependencies
- Direct includes/imports: <cstdint>, "sanitizer_common/sanitizer_internal_defs.h", "xray_defs.h"
- Depends on XRay runtime globals, sanitizer_common support, target ABI conventions, and compiler-emitted sled layouts.
- Assembly files are target-specific and integrate with builtins/sanitizer assembly macro headers where included.

## Integration Points
- Integrated into compiler-rt XRay runtime builds for supported targets.
- Called from compiler-inserted instrumentation sleds or from XRay runtime components that manage logging, timing, or patching.

## Risks
- Patching writes executable code in a required order; reordering can expose partially patched sleds to running threads.
- Relative trampoline offsets must remain within signed 32-bit reach.
- CPU feature and TSC-frequency probing controls whether real timestamp support is considered usable.

## Test/Build Signals
- Build signal is compiler-rt XRay runtime compilation on target configurations that include this architecture or utility.
