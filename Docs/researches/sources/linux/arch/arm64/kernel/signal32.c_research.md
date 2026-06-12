# Research: sources/linux/arch/arm64/kernel/signal32.c

## Purpose
- Implements compat AArch32 signal frame save/restore and delivery on arm64 for 32-bit userspace tasks.
- Translates between arm64 internal task state and the legacy 32-bit signal ABI, including VFP context layout and sigreturn trampolines.

## Important APIs/Data Structures
- `struct compat_vfp_sigframe` and `struct compat_aux_sigframe`: encode AArch32 VFP state in the signal frame.
- Restore paths: `compat_restore_sigframe()`, `COMPAT_SYSCALL_DEFINE0(sigreturn)`, `COMPAT_SYSCALL_DEFINE0(rt_sigreturn)`.
- Delivery helpers: `compat_get_sigframe()`, `compat_setup_return()`, `compat_setup_sigframe()`, `compat_setup_rt_frame()`, `compat_setup_frame()`.

## Control Flow
- Signal return validates 8-byte stack alignment, restores the signal mask, GPRs, CPSR-derived `pstate`, optional altstack, and VFP state, then returns saved `r0`.
- Delivery computes the compat frame location, fills `ucontext`, VFP aux records, and siginfo when needed, then rewrites registers for ARM or Thumb handler entry and the appropriate restorer code.
- `compat_setup_restart_syscall()` ensures restarted compat syscalls use the 32-bit restart syscall number in `r7`.

## Dependencies
- Depends on compat signal ABI definitions, FPSIMD save/restore helpers, VDSO sigreturn page setup, and generic signal infrastructure.
- Uses `valid_user_regs()` from `ptrace.c` to sanitize restored register state.

## Integration Points
- Called from native `signal.c` when the current task is compat/AArch32.
- Pairs with `sigreturn32.S`, which contains the actual in-memory restorer instruction sequences referenced when `SA_RESTORER` is absent.

## Risks
- Endianness handling for VFP state is subtle because internal storage is 128-bit while the compat ABI is 64-bit-register based.
- ARM vs Thumb return setup, CPSR translation, and compat syscall restart rules are all ABI-sensitive.
- Bad-frame handling intentionally falls back to `arm64_notify_segfault()`, so malformed user frames terminate the task.

## Test/Build Signals
- Static assertions pin compat `siginfo_t` offsets and size.
- Runtime validation appears through compat signal delivery/return behavior and `-EFAULT`/`-EINVAL` paths during frame restore.

