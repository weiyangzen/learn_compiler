# Research: sources/linux/arch/mips/kernel/signal_o32.c

## Purpose
- Implements o32 compatibility signal frame construction and sigreturn handling.
- Adapts 32-bit `sigcontext32` and `ucontext32` layouts to the shared MIPS signal machinery.

## Important APIs/Data Structures
- `struct sigframe32`, `struct ucontext32`, and `struct rt_sigframe32` describe o32 legacy and realtime frames.
- `setup_sigcontext32()` and `restore_sigcontext32()` marshal registers, DSP state, and FP context through `protected_*_fp_context()`.
- `setup_frame_32()`, `setup_rt_frame_32()`, `sys32_sigreturn()`, and `sys32_rt_sigreturn()` provide the ABI entry points.
- `struct mips_abi mips_abi_32` binds the ABI to `vdso_image_o32`.

## Control Flow
- Delivery path selects `setup_frame_32()` or `setup_rt_frame_32()` based on `siginfo` usage.
- Setup routines reserve a signal frame, write register state and converted signal masks, then retarget `a0`-`a2`, stack pointer, return address, and EPC to the handler.
- Sigreturn routines read masks and contexts back from userspace, restore blocked state and registers, then return through `syscall_exit`.

## Dependencies
- Depends on `signal.c` for frame placement, common sigcontext save/restore, and FP policy.
- Uses compat sigset and compat altstack conversion helpers plus DSP register helpers.

## Integration Points
- Used when a 64-bit kernel runs o32 tasks or when o32 ABI support is enabled.
- Integrates with VDSO return trampolines via the ABI descriptor.

## Risks
- The o32 frame format packs 32-bit state tightly; offset mistakes or sign-extension errors would break userspace ABI compatibility.
- Both legacy and realtime paths must stay consistent with the shared FP save/restore code or signal returns can corrupt thread state.

## Test/Build Signals
- Build signal is the populated `mips_abi_32` object and the o32 syscall entry points.
- Runtime validation comes from successful o32 signal delivery/return, altstack restoration, and restart through `__NR_O32_restart_syscall`.
