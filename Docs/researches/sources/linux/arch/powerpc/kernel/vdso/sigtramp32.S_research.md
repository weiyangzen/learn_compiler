# Research: sources/linux/arch/powerpc/kernel/vdso/sigtramp32.S

## Purpose
This file defines the 32-bit signal trampoline entry points placed in the vDSO, along with detailed DWARF unwind metadata describing saved register locations for signal frames.

## Important APIs/Data Structures
- Exported trampoline symbols: `__kernel_sigtramp32` and `__kernel_sigtramp_rt32`.
- Each trampoline issues `sc` with `__NR_sigreturn` or `__NR_rt_sigreturn`.
- The `.eh_frame` section is built manually via macros such as `cfa_save`, `rsave`, `vsave_*`, `EH_FRAME_GEN`, `EH_FRAME_FP`, and `EH_FRAME_VMX`.

## Control Flow
The executable path is tiny: enter trampoline, load the proper syscall number, and trap back into the kernel to perform sigreturn. Most of the file instead encodes unwind descriptions so unwinders can reconstruct GP, FP, and optional VMX state from the signal frame layout.

## Dependencies
- PowerPC signal-frame layout conventions, `pt_regs` offsets, and optional Altivec save-area conventions.
- vDSO linker script exports and kernel code that needs visible sigtramp symbols.

## Integration Points
- Used by the kernel when arranging 32-bit signal delivery on PPC64 systems.
- Needed by libc and unwinders to identify trampoline frames and walk stacks correctly.

## Risks
- The unwind metadata is layout-sensitive and difficult to maintain; any mismatch with actual signal-frame construction breaks backtraces and exception unwinding.
- The file explicitly uses compatibility hacks for older unwind behavior, so cleanup without broad compatibility testing is risky.

## Test/Build Signals
- Exported in the 32-bit vDSO linker script and aliased via `VDSO_sigtramp32` symbols.
- Validation is runtime-oriented: signal delivery/return and reliable stack unwinding through signal frames.
