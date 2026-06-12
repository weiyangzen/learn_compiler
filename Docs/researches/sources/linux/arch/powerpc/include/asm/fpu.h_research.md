# Research: sources/linux/arch/powerpc/include/asm/fpu.h

## Purpose
Provides a small kernel-only API for borrowing the FPU safely on PowerPC. It is meant for kernel code that needs temporary floating-point access without exposing lazy-save details.

## Important APIs/Data Structures
- `kernel_fpu_available()` checks whether the CPU exposes kernel-usable FPU support.
- `kernel_fpu_begin()` disables preemption and enables kernel FP state.
- `kernel_fpu_end()` disables kernel FP use and reenables preemption.

## Control Flow
- Callers check availability, then bracket FP-using code with `kernel_fpu_begin()` and `kernel_fpu_end()`.
- The wrappers enforce the expected sequencing: preemption off before enabling FP, then reverse the order on exit.

## Dependencies
- Uses `cpu_has_feature()` from `asm/cpu_has_feature.h`.
- Uses context-switch helpers from `asm/switch_to.h`.
- Uses generic preemption control from `linux/preempt.h`.

## Integration Points
- Intended for architecture code or drivers that need FP operations in kernel context.
- Coordinates with the context-switch layer so FP state ownership stays coherent.

## Risks
- Missing `kernel_fpu_end()` would leave preemption disabled and FP state exposed.
- Using the API without availability checks can break on cores that report `CPU_FTR_FPU_UNAVAILABLE`.

## Test/Build Signals
- Build-time coverage is minimal because the interface is inline.
- Runtime validation comes from callers that execute FP code in preemptible kernel context without corrupting task FP state.
