# Research: sources/linux/arch/powerpc/kernel/signal_64.c

## Purpose
Implements 64-bit PowerPC signal frame construction, signal return, and `swapcontext()` support. The file bridges kernel thread state with user-visible `ucontext`/`sigcontext` layouts, including optional Altivec, VSX, and transactional memory state.

## Important APIs/data structures
- `struct rt_sigframe`: on-stack layout for realtime signal delivery, including `ucontext`, optional transactional `ucontext`, trampoline instructions, and `siginfo`.
- `get_min_sigframe_size_64()`: exports the minimum frame size used by signal code.
- `prepare_setup_sigcontext()`: flushes FP/VMX/VSX state from CPU to `thread_struct` before frame construction.
- `__unsafe_setup_sigcontext()`: writes GPR/FPR/VMX/VSX state into a user `sigcontext`.
- `setup_tm_sigcontexts()`: emits both checkpointed and transactional contexts for TM-aware tasks.
- `__unsafe_restore_sigcontext()`: restores user register state from `sigcontext` into `current->thread`.
- `restore_tm_sigcontexts()`: restores checkpointed and transactional state, re-enables TM, and recheckpoints.
- `setup_trampoline()`: builds a user stack trampoline that calls `rt_sigreturn` when no VDSO trampoline exists.
- `SYSCALL_DEFINE3(swapcontext)`: saves one context and restores another.
- `SYSCALL_DEFINE0(rt_sigreturn)`: tears down the signal frame and restores execution state.
- `handle_rt_signal64()`: main signal delivery path for 64-bit tasks.

## Control flow
- Delivery path:
  `handle_rt_signal64()` selects a signal frame with `get_sigframe()`, prepares user write access, stores metadata, emits `ucontext`, then either writes a normal context or two TM contexts.
- After context creation, it copies `siginfo`, clears FPSCR, chooses either the VDSO trampoline or a stack trampoline, allocates a dummy caller frame, and rewrites the pt_regs return state so `rfid` returns into the user handler.
- Return path:
  `rt_sigreturn()` validates the user frame, restores the blocked signal mask, handles TM cleanup or TM recheckpoint restore if needed, otherwise performs a normal sigcontext restore, restores the alternate signal stack state, and forces `TIF_RESTOREALL`.
- Context switch API path:
  `swapcontext()` optionally saves the current context into `old_ctx`, validates the size and VSX compatibility of `new_ctx`, restores the new sigcontext, updates the blocked mask, and returns through the same slow return path used by signal return.

## Dependencies
- User ABI headers: `asm/sigcontext.h`, `asm/ucontext.h`.
- Thread state helpers: `flush_fp_to_thread()`, `flush_altivec_to_thread()`, `flush_vsx_to_thread()`, `load_fp_state()`, `load_vr_state()`.
- User copy helpers and access windows: `user_write_access_begin()`, `unsafe_copy_*`, `copy_siginfo_to_user()`.
- Transactional memory support: `tm_enable()`, `tm_recheckpoint()`, `tm_reclaim_current()`, TM feature bits and thread checkpoint fields.
- VDSO integration: `VDSO64_SYMBOL(..., sigtramp_rt64)`.

## Integration points
- Called from the generic PowerPC signal handling path through `handle_rt_signal64()`.
- Consumes and mutates `current->thread.regs`, FP/VR/VSX state, and TM checkpoint state shared with low-level context switch and TM assembly code.
- Uses syscall numbers and user trampolines to re-enter the kernel via `rt_sigreturn`.
- Interacts with alternate signal stacks and process signal masks managed by core signal code.

## Risks
- Mixed FP/VMX/VSX/TM state handling is highly stateful; incorrect MSR bits or partial state copies would corrupt user execution state.
- `swapcontext()` explicitly kills the task with `SIGSEGV` on some restore faults because partial register restore would leave pt_regs inconsistent.
- TM restore is sensitive to preemption and faulting after MSR[TS] changes; the file contains careful sequencing to avoid TM bad-state failures.
- User-provided context sizes can omit VSX state; the file must reject incompatible combinations of size and MSR flags.

## Test/build signals
- Build signals:
  heavy compile-time branching under `CONFIG_ALTIVEC`, `CONFIG_VSX`, `CONFIG_PPC_TRANSACTIONAL_MEM`, and ABI/VDSO configuration.
- Runtime signals:
  error paths return `-EFAULT`/`-EINVAL`, call `signal_fault()`, or force `SIGSEGV`.
- Practical coverage targets:
  signal delivery and return on plain 64-bit tasks, Altivec/VSX tasks, TM-active tasks, VDSO-present vs trampoline fallback, and `swapcontext()` with old and short ucontext layouts.
