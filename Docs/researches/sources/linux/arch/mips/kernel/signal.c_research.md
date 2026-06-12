# Research: sources/linux/arch/mips/kernel/signal.c

## Purpose
- Implements the core MIPS signal-delivery and signal-return path for the native ABI.
- Builds and restores `sigcontext`/`ucontext` state, including FP and optional MSA extended context.
- Drives resume-time signal handling through `do_notify_resume()`.

## Important APIs/Data Structures
- `struct sigframe` and `struct rt_sigframe` define legacy and realtime user stack layouts.
- `struct mips_abi mips_abi` publishes frame builders, restart syscall number, sigcontext offsets, and VDSO image hooks.
- `protected_save_fp_context()` and `protected_restore_fp_context()` encapsulate FPU/MSA save-restore policy.
- `setup_sigcontext()`, `restore_sigcontext()`, `get_sigframe()`, `handle_signal()`, `do_signal()`, and `do_notify_resume()` are the main control points.

## Control Flow
- `do_notify_resume()` re-enables IRQs, handles pending uprobes, then drives signal delivery and other user-resume work.
- `do_signal()` asks `get_signal()` for a pending signal; if present it calls `handle_signal()`, otherwise it resolves restarted syscalls and restores the saved mask.
- `handle_signal()` rolls back delay-slot emulation state, rewrites restartable syscall state, selects legacy or RT frame construction via the current ABI, and finishes with `signal_setup_done()`.
- `sys_sigreturn()` and `sys_rt_sigreturn()` read the frame from user stack, restore blocked masks and register state, optionally restore altstack state, and jump to `syscall_exit`.

## Dependencies
- Depends on generic signal core helpers such as `get_signal()`, `do_sigaction()`, `signal_setup_done()`, and sigmask helpers.
- Consumes architecture state from `struct pt_regs`, FPU helpers, DSP helpers, MSA helpers, and delay-slot emulation helpers.
- Uses VDSO offsets from `current->thread.abi->vdso` to set return trampolines.

## Integration Points
- Serves as the shared implementation used by the ABI-specific wrappers in `signal32.c`, `signal_n32.c`, and `signal_o32.c`.
- Hooks into resume-to-user flow through `do_notify_resume()`.
- Integrates with uprobes via `_TIF_UPROBE` handling and with restartable sequences via `rseq_signal_deliver()`.

## Risks
- User stack frame sizing is sensitive to ABI offsets, alternate stacks, and optional extended context; mistakes produce badframe `SIGSEGV`s or ABI breakage.
- FP/MSA handling mixes live hardware state, lazy ownership, and preemption-sensitive save/restore paths; races or wrong feature assumptions can corrupt userspace state.
- Restarted syscall rewriting mutates saved register state directly, so incorrect cases can repeat or suppress syscalls incorrectly.

## Test/Build Signals
- `arch_initcall(signal_setup)` validates shared frame layout assumptions with `BUILD_BUG_ON` and selects FP save/restore strategy at boot.
- Presence of `SYSCALL_DEFINE` entries and exported ABI object initialization are strong build-time linkage points.
- No selftest lives in this file; practical validation signals come from successful signal delivery/return, FP signal handling, and resume-from-syscall behavior.
