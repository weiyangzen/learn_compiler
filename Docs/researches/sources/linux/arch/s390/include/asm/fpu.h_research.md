# Research: sources/linux/arch/s390/include/asm/fpu.h

## Purpose
Implements the arch-level protocol for safe in-kernel use of s390 floating-point and vector state, including save/restore helpers for user state and nested kernel use.

## Important APIs/data structures
Important entry points are `load_fpu_state`, `save_fpu_state`, `__kernel_fpu_begin`, `__kernel_fpu_end`, `kernel_fpu_begin`, `kernel_fpu_end`, `save_user_fpu_regs`, and conversion helpers like `fpregs_store`/`fpregs_load`. Flag groups such as `KERNEL_FPC`, `KERNEL_VXR_LOW`, `KERNEL_VXR_HIGH`, and `KERNEL_FPR` define the requested state slice.

## Control flow
The flow is: mark requested kernel FPU bits in `current->thread.kfpu_flags`, save any still-live user-owned slices into `thread->ufpu`, optionally save outer kernel-owned slices for nesting, run the caller’s FPU code, then restore and drop the flag mask on exit. Size checks guard the stack object against the requested vector register span.

## Dependencies
Depends on scheduler/thread state, `asm/fpu-types.h`, and the single-instruction wrappers in `asm/fpu-insn.h`. Atomic bit operations and barriers are used to coordinate nested use and interrupt/context-switch interactions.

## Integration points
This header is the contract all s390 kernel subsystems must follow before issuing vector/FPU instructions. It also bridges between task FPU storage, signal/ptrace register formats, and low-level instruction wrappers.

## Risks
Incorrect flag selection or mismatched save-area size can lose register state or overwrite stack memory. The code also relies on precise `ufpu_flags`/`kfpu_flags` transitions; races or missing barriers would produce intermittent corruption that is hard to debug.

## Test/build signals
The main signals are successful compilation against `thread_struct` and `_s390_fp_regs`, plus runtime stability in preemptible, interrupt, signal, and KVM contexts that exercise nested kernel-FPU use. There is no standalone test path in the header itself.
