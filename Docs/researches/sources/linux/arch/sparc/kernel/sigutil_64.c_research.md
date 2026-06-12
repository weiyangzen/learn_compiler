# Research: sources/linux/arch/sparc/kernel/sigutil_64.c

## Purpose
This file implements SPARC64 signal-frame save and restore helpers for floating-point state and register-window spill state. It is part of signal delivery and `sigreturn` handling, translating in-kernel thread state into the user-visible `__siginfo_fpu_t` and `__siginfo_rwin_t` layouts and vice versa.

## Important APIs/data structures
- `save_fpu_state(struct pt_regs *regs, __siginfo_fpu_t __user *fpu)`: copies current thread floating-point register banks, FSR, GSR, and FPRS into the user signal frame.
- `restore_fpu_state(struct pt_regs *regs, __siginfo_fpu_t __user *fpu)`: reloads floating-point state from user memory and clears `TSTATE_PEF` so the FPU enable path is re-established safely.
- `save_rwin_state(int wsaved, __siginfo_rwin_t __user *rwin)`: serializes saved register windows from `thread_info`.
- `restore_rwin_state(__siginfo_rwin_t __user *rp)`: restores saved register windows and then drives `synchronize_user_stack()`.
- `current_thread_info()->fpregs`, `fpsaved`, `xfsr`, `gsr`, `reg_window`, `rwbuf_stkptrs`: the core per-thread state being marshaled.
- SPARC flags and helpers: `FPRS_DL`, `FPRS_DU`, `fprs_write()`, `set_thread_wsaved()`, `get_thread_wsaved()`.

## Control flow
- Signal save path calls `save_fpu_state()`, which reads the thread-local FPRS state, conditionally copies the lower and upper floating-point halves, then writes scalar status fields.
- Signal restore path first validates 8-byte alignment of the user pointer, fetches `si_fprs`, disables current FPU state via `fprs_write(0)` and `regs->tstate &= ~TSTATE_PEF`, then reloads the register banks and status fields before marking the saved FPU bits in `fpsaved[0]`.
- Register-window save writes `wsaved` first, then iterates over each saved window, copying the window body and saved stack pointer.
- Register-window restore validates alignment and bounds (`wsaved <= NSWINS`), reloads each saved window from user memory, updates the thread’s saved-window count, and invokes `synchronize_user_stack()`. Failure after synchronization is surfaced if windows remain unsynchronized.

## Dependencies
- Linux uaccess helpers: `copy_to_user`, `copy_from_user`, `get_user`, `put_user`.
- SPARC signal and register definitions from `<asm/sigcontext.h>`, `<asm/ptrace.h>`, and `<asm/switch_to.h>`.
- Internal signal utility declarations from `"sigutil.h"`.

## Integration points
- Used by SPARC64 signal setup and return code, likely from the architecture-specific signal delivery path that builds or consumes signal frames.
- Interacts directly with `thread_info`, so its correctness is tightly coupled to low-level context-switch and trap/FPU ownership logic.
- `restore_rwin_state()` bridges signal return with the register-window spill/fill machinery by forcing user-stack synchronization.

## Risks
- User-pointer corruption or misalignment causes partial restores; the code accumulates copy errors rather than short-circuiting, so callers must treat any nonzero return as fatal.
- `restore_fpu_state()` ORs new FPRS bits into `fpsaved[0]` rather than replacing them, which depends on surrounding code having cleared state correctly.
- Register-window restore relies on `synchronize_user_stack()` fully draining outstanding windows; residual windows become `-EFAULT`.
- The `regs` parameter is unused in `save_fpu_state()`, indicating interface coupling rather than local need.

## Test/build signals
- Builds only in the SPARC64 kernel configuration path.
- No self-tests are present here; expected validation comes from signal-delivery, `sigreturn`, FPU, and register-window regression behavior.
- Compiler-visible signals include strict user-pointer typing and architecture-specific structs, so mismatched ABI definitions would fail build or break runtime signal handling.
