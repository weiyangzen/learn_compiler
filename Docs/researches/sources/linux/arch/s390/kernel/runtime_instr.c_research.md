# Research: sources/linux/arch/s390/kernel/runtime_instr.c

## Purpose
This file implements the s390 runtime instrumentation user API. It allocates, initializes, loads, disables, and frees per-task runtime-instrumentation control blocks and exposes the `s390_runtime_instr` syscall.

## Important APIs/data structures
- Global `runtime_instr_empty_cb`: zero/empty control block used to disable RI in hardware.
- `runtime_instr_release(struct task_struct *tsk)`: frees a task’s RI control block.
- `disable_runtime_instr()`: unloads RI for the current task and clears the RI PSW bit.
- `init_runtime_instr_cb(struct runtime_instr_cb *cb)`: seeds supported control fields.
- `SYSCALL_DEFINE2(s390_runtime_instr, int command, int signum)`.

## Control flow
- `s390_runtime_instr` first rejects the API if facility 64 is unavailable.
- `S390_RUNTIME_INSTR_STOP` calls `disable_runtime_instr()`, which loads the empty control block, frees the task’s private block, nulls the thread pointer, and clears `PSW_MASK_RI` in the saved regs so the task cannot return to user mode with RI still enabled.
- `S390_RUNTIME_INSTR_START` allocates or reuses a task-private control block, zeros it, initializes required fields, stores it in `current->thread.ri_cb`, and loads it into hardware with preemption disabled.
- The historical `signum` parameter is intentionally ignored for compatibility with older user space.

## Dependencies
- s390 runtime-instrumentation hardware helpers and data structures.
- Task-stack helpers for `task_pt_regs(current)`.
- Process lifetime code in `process.c`, which calls `runtime_instr_release()` when a task struct is released.

## Integration points
- User-space entry point via the `s390_runtime_instr` syscall.
- Ptrace/regset code in `ptrace.c` exposes the same control block for debugger access and validation.

## Risks
- Returning to user mode with an RI-enabled PSW but no loaded control block causes specification exceptions, which is why `disable_runtime_instr()` explicitly patches the saved PSW.
- The API is current-task only and manipulates hardware state under preemption disable; misuse outside that model would race badly.

## Test/build signals
- Build signal: syscall registration through `SYSCALL_DEFINE2`.
- Runtime validation includes start/stop syscall behavior, correct cleanup on task exit, and ptrace/regset interoperability with RI control blocks.
