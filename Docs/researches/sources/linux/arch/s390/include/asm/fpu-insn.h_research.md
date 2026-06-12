# Research: sources/linux/arch/s390/include/asm/fpu-insn.h

## Purpose
Wraps individual s390 floating-point and vector instructions as C inline helpers so kernel code can use them inside guarded kernel-FPU sections while still cooperating with instrumentation.

## Important APIs/data structures
Key helpers include `fpu_ld`, `fpu_std`, `fpu_lfpc_safe`, `fpu_vl`, `fpu_vst`, `fpu_vlm`, `fpu_vstm`, and small arithmetic/vector primitives like `fpu_vab`, `fpu_vperm`, and `fpu_vzero`. Data movement uses `freg_t`, `__vector128`, and plain scalar register arguments.

## Control flow
Most helpers are single-instruction wrappers with a mandatory `"memory"` clobber. The notable control-flow case is `fpu_lfpc_safe`, which installs an exception-table fixup so invalid user-derived FPC values trap back to a safe path instead of killing the kernel.

## Dependencies
Depends on `linux/instrumented.h`, `linux/kmsan.h`, `asm/asm-extable.h`, and the assembler macro file `asm/fpu-insn-asm.h`. Several helpers branch on `CONFIG_CC_HAS_ASM_AOR_FORMAT_FLAGS` to choose direct memory operands versus address setup in a scratch GPR.

## Integration points
`asm/fpu.h` builds higher-level save/restore logic on top of these wrappers. Any arch code that needs vector/FPU instructions without handwritten inline assembly should route through this header to preserve instrumentation and exception-table semantics.

## Risks
Calling these helpers outside `kernel_fpu_begin()`/`kernel_fpu_end()` regions can corrupt task FPU state. The inline assembly constraints are also fragile: wrong register classes, missing barriers, or compiler capability mismatches would surface as subtle corruption rather than obvious build failures.

## Test/build signals
Build signals come from s390 inline-assembly compilation under both sides of `CONFIG_CC_HAS_ASM_AOR_FORMAT_FLAGS`. Runtime confidence comes from FPU state save/restore users, ptrace/signal/KVM paths using `fpu_lfpc_safe`, and sanitizer-enabled kernels not regressing on instrumented loads/stores.
