# Research: sources/linux/arch/sparc/kernel/sigutil_32.c

## Purpose
This file implements the shared SPARC32 signal helpers declared in `sigutil.h`. It snapshots and restores FPU state into signal-frame payloads and serializes the buffered register-window save area used when signals interrupt code with outstanding windows.

## Important APIs/Data Structures
- `save_fpu_state()`, `restore_fpu_state()`
- `save_rwin_state()`, `restore_rwin_state()`
- Data touched in `current->thread` and `current_thread_info()`: `float_regs`, `fsr`, `fpqueue`, `fpqdepth`, `reg_window`, `rwbuf_stkptrs`, `w_saved`.

## Control Flow
`save_fpu_state()` first ensures the current task’s live FPU state is saved into thread storage, handling SMP and UP ownership rules differently, then copies registers, FSR, and optional FP queue data to the userspace signal payload and clears the task’s used-math marker. `restore_fpu_state()` validates alignment and access, clears any live FPU ownership marker, marks the task as using math, clears `TIF_USEDFPU`, and copies saved register/queue state back from userspace. `save_rwin_state()` records the number of saved windows and copies each buffered `reg_window32` plus its stack pointer into the signal payload. `restore_rwin_state()` validates alignment, bounds-checks `wsaved`, copies the saved windows and stack pointers back into thread info, invokes `synchronize_user_stack()` to push them toward user memory, and returns failure if any buffered windows remain afterward.

## Dependencies
- Low-level FPU helpers: `fpsave()`, PSR manipulation, `used_math()`/`set_used_math()`.
- Thread flags such as `TIF_USEDFPU`.
- Signal payload layouts from `asm/sigcontext.h`.
- `synchronize_user_stack()` from process code.

## Integration Points
All SPARC signal implementations in this subset depend on these helpers for optional frame tails. `process_32.c` and `process_64.c` define the underlying window-buffer and FPU ownership behavior that this file serializes for signals.

## Risks
The helpers move state between live hardware, thread storage, and userspace buffers. If ownership bits, queue depth, or saved-window counts get out of sync, signal return may resurrect stale FPU state or leave register windows stranded. The `restore_rwin_state()` postcondition that `w_saved` must become zero is a deliberate correctness check and a likely failure point if stack copies cannot complete.

## Test/Build Signals
There are no direct tests. Runtime signals are reliable preservation of floating-point and register-window state across signal handlers, especially on SMP where ownership is tracked per task with `TIF_USEDFPU`, and absence of `-EFAULT` failures on valid aligned signal-frame payloads.
