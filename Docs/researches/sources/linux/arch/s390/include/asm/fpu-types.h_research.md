# Research: sources/linux/arch/s390/include/asm/fpu-types.h

## Purpose
Defines the canonical storage layouts used by s390 code to represent full task FPU/vector state and temporary kernel-owned FPU save areas.

## Important APIs/data structures
The core types are `struct fpu`, `struct kernel_fpu_hdr`, and `struct kernel_fpu`. Macro families `KERNEL_FPU_STRUCT()` and `DECLARE_KERNEL_FPU_ONSTACK*()` generate fixed-size on-stack save areas for 8, 16, or 32 vector registers.

## Control flow
This file has no runtime logic. Its influence is structural: callers choose a save-area size, instantiate the generated type, and pass it into higher-level save/restore routines in `asm/fpu.h`.

## Dependencies
Includes `asm/sigcontext.h` for `_s390_fp_regs`, `freg_t`, `__vector128`, and `__NUM_VXRS`. Alignment requirements are embedded directly in the type definitions.

## Integration points
`asm/fpu.h` and thread/FPU state management code consume these layouts directly. Signal handling, ptrace, and KVM register code rely on compatible vector/FPC packing.

## Risks
These structures define ABI-adjacent in-memory layouts, so changing field order, alignment, or vector counts would ripple into save/restore correctness. The flexible-array `struct kernel_fpu` also depends on callers pairing flags with the correct allocated size.

## Test/build signals
Build-time signals are type compatibility with `asm/fpu.h` and any code using `DECLARE_KERNEL_FPU_ONSTACK*()`. Runtime validation comes indirectly from successful FPU context switches, signal frame handling, and nested kernel FPU users.
