# Research: sources/linux/arch/powerpc/kernel/vdso/sigtramp64.S

## Purpose
This file implements the 64-bit realtime signal trampoline for the vDSO and supplies matching DWARF unwind metadata for 64-bit signal frames.

## Important APIs/Data Structures
- Exported symbols `__kernel_start_sigtramp_rt64` and `__kernel_sigtramp_rt64` together form the visible trampoline.
- The executable path uses `bctrl` to invoke the user handler, adjusts the stack by `__SIGNAL_FRAMESIZE`, then issues `sc` with `__NR_rt_sigreturn`.
- Manual `.eh_frame` generation mirrors 64-bit `pt_regs`, FP, and optional VMX layouts.

## Control Flow
The kernel enters `__kernel_start_sigtramp_rt64`, which calls the user handler indirectly. When the handler returns, control lands in `__kernel_sigtramp_rt64`, which fixes the stack and traps into `rt_sigreturn`. The remaining bulk of the file provides unwind formulas for the runtime frame layout.

## Dependencies
- 64-bit PowerPC signal-frame and register-save conventions.
- Optional Altivec state layout.
- Export/link behavior controlled by the 64-bit vDSO linker script.

## Integration Points
- Used by signal delivery for 64-bit PowerPC tasks.
- Relied on by glibc and unwinders to recognize the trampoline and reconstruct register state.

## Risks
- The split-function layout exists specifically for userspace frame identification; changing symbol placement can break libc assumptions.
- Unwind metadata again must stay in exact sync with actual frame construction.

## Test/Build Signals
- Exported by the 64-bit vDSO linker script and aliased as `VDSO_sigtramp_rt64`.
- Runtime validation is correct signal return and unwinding across signal handlers.
