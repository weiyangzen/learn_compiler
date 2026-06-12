# Research: sources/linux/arch/m68k/kernel/signal.c

## Purpose
This file implements m68k signal delivery and return, including signal-frame layout, alternate-stack handling, syscall restart rules, and architecture-specific FPU/trap-frame preservation.

## Important APIs/data structures
Key structures are `struct sigframe`, `struct rt_sigframe`, `struct sigcontext`, `struct ucontext`, and the architecture trap frame embedded after `struct pt_regs`. Important functions are `fixup_exception()`, `restore_fpu_state()`, `rt_restore_fpu_state()`, `save_fpu_state()`, `rt_save_fpu_state()`, `restore_sigcontext()`, `rt_restore_ucontext()`, `do_sigreturn()`, `do_rt_sigreturn()`, `setup_frame()`, `setup_rt_frame()`, `handle_restart()`, `handle_signal()`, `do_signal()`, and `do_notify_resume()`.

## Control flow
On delivery, `do_notify_resume()` checks pending signal or resume work. `do_signal()` fetches the next signal, restarts or aborts an interrupted syscall as needed, and builds either a classic or real-time user stack frame. Frame setup copies register/FPU state, optional extra exception-frame data, retcode trampolines, and signal masks, then pivots USP and PC to the handler. On return, `do_sigreturn()` or `do_rt_sigreturn()` restores the blocked mask, registers, USP, FPU state, altstack state, and potentially reconstructs a larger exception frame via `mangle_kernel_stack()`.

## Dependencies
It depends on generic signal infrastructure, resume-user-mode helpers, exception tables, uaccess, cache flush helpers, and m68k trap/FPU/ucontext definitions. Behavior differs sharply across MMU, ColdFire, and hardware-FPU versus emulated-FPU configurations.

## Integration points
Low-level trap/syscall return paths call `do_notify_resume()`. `traps.c` and `process.c` share the same `pt_regs`, `switch_stack`, and FPU conventions. The file also encodes ABI-sensitive signal trampoline instructions for MMU and non-MMU variants.

## Risks
This file is one of the most ABI-sensitive parts of the port. Mistakes in frame sizing, `stkadj`, FPU context validation, or retcode encoding can break userspace signal handlers, cause unreturnable signals, or open privilege bugs. The code explicitly copes with many CPU-specific trap-frame formats, which increases maintenance risk.

## Test/build signals
Strong runtime signals are working `sigreturn`/`rt_sigreturn`, correct restart behavior for interrupted syscalls, functional alternate stacks, and stable FPU state across signals. Build-time `BUILD_BUG_ON` checks for `siginfo_t` layout are an important ABI guardrail.
