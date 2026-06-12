# Research: sources/llvm-project/compiler-rt/lib/xray/xray_x86_64.cpp

## Purpose
Implements x86_64 XRay sled patching and CPU/TSC capability probing for runtime instrumentation.

## Important APIs/Data Structures
- Includes/imports: "cpuid.h", "sanitizer_common/sanitizer_common.h", "sanitizer_common/sanitizer_posix.h", "xray_defs.h", "xray_interface_internal.h", <sys/types.h>, <sys/sysctl.h>, <zircon/syscalls.h> (16 total)
- Primary declarations/symbols: retryingReadSome, readValueFromFile, getTSCFrequency, getTSCFrequency, getTSCFrequency, patchFunctionEntry, patchFunctionExit, patchFunctionTailExit, patchCustomEvent, patchTypedEvent (11 total)
- patchFunctionEntry, patchFunctionExit, patchFunctionTailExit, patchCustomEvent, and patchTypedEvent rewrite XRay sled bytes.
- XRaySledEntry and XRayTrampolines provide the patch location and trampoline destinations.

## Control Flow
- Control flow is defined by declarations and helper routines in this file and by callers elsewhere in compiler-rt.
- Each patch routine computes the relative trampoline displacement, verifies signed 32-bit reach, writes operand bytes first, then atomically flips the leading opcode.
- Unpatching restores the original jump/return/nop selector bytes for the sled kind.
- probeRequiredCPUFeatures() uses cpuid and TSC frequency detection before enabling native x86_64 timing support.

## Dependencies
- Direct includes/imports: "cpuid.h", "sanitizer_common/sanitizer_common.h", "sanitizer_common/sanitizer_posix.h", "xray_defs.h", "xray_interface_internal.h", <sys/types.h>, <sys/sysctl.h>, <zircon/syscalls.h>, <atomic>, <cstdint> (16 total)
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
