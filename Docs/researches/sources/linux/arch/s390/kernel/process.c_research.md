# Research: sources/linux/arch/s390/kernel/process.c

## Purpose
This file implements s390 process/thread lifecycle mechanics: fork/clone register setup, exec-time thread resets, context switching, wait-channel lookup, and stack/brk randomization.

## Important APIs/data structures
- `__ret_from_fork()`, `copy_thread()`, `arch_dup_task_struct()`, `arch_release_task_struct()`, and `__switch_to()`.
- `struct fake_frame` inside `copy_thread()` models the initial kernel stack layout for a new task.
- `arch_setup_new_exec()`, `execve_tail()`, `arch_align_stack()`, `arch_randomize_brk()`.
- Integration with runtime instrumentation and guarded storage via `runtime_instr_release()` and `guarded_storage_release()`.

## Control flow
- `__ret_from_fork()` completes scheduler tail work, dispatches kernel-thread entry functions when the child is not returning to user mode, clears syscall bookkeeping, and exits to user mode.
- `arch_dup_task_struct()` saves user FPU state, copies the source task struct wholesale, then explicitly nulls runtime-instrumentation and guarded-storage pointers so fork failure paths cannot double-free them.
- `copy_thread()` builds the child’s initial stack frame, seeds access-register state, clears PER/single-step/debugging state, sets timers and restart metadata, and branches between kernel-thread setup and user-thread cloning. User threads inherit current registers but clear the RI PSW bit and optionally install TLS in access registers 0/1.
- `__switch_to()` saves/restores user and kernel FPU state, access registers, runtime-instrumentation control blocks, guarded-storage control blocks, and control registers before handing off to assembly switch code.
- `__get_wchan()` walks the saved stack with the s390 unwinder until it finds the first non-scheduler frame.

## Dependencies
- Scheduler/core process code, unwinder support, FPU/save-restore helpers, access-register helpers, runtime instrumentation, guarded storage, and lowcore program-parameter handling.
- `ptrace.c` provides `update_cr_regs()`, which is called during context switch.

## Integration points
- Core architecture hooks consumed by generic fork/exec/switch code.
- Interacts with runtime instrumentation (`runtime_instr.c`) and guarded-storage subsystems for per-task resource lifetime.
- Feeds lowcore `current_pid` / program-parameter state during exec transitions.

## Risks
- Much of the logic depends on exact s390 stack/register conventions; errors in the synthetic fork frame would break both user and kernel thread startup.
- `arch_dup_task_struct()` intentionally copies then nulls special pointers; reordering that logic would reintroduce premature frees on fork failure.
- RI state is cleared in child registers after copying current regs, so future changes to the child register path need to preserve that ordering.

## Test/build signals
- Build signal is successful linkage of the arch process hooks.
- Runtime validation includes user fork/clone, kernel-thread creation, TLS setup, exec transitions, single-step state reset, and `wchan` visibility in procfs/debuggers.
