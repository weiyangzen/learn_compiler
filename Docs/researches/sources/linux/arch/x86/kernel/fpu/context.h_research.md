# Research: sources/linux/arch/x86/kernel/fpu/context.h

## Purpose
This header defines the core inline state-tracking helpers for x86 FPU context ownership. It expresses when FPU registers are considered valid for a task on a CPU and provides the inline restore path used when returning to userspace.

## Important APIs/data structures
- `__cpu_invalidate_fpregs_state()` and `__fpu_invalidate_fpregs_state()`: invalidate CPU-side and task-side ownership metadata.
- `fpregs_state_valid()`: tests whether the current CPU register file matches a given `struct fpu`.
- `fpregs_deactivate()` and `fpregs_activate()`: update per-CPU ownership state and emit tracepoints.
- `fpregs_restore_userregs()`: internal helper that restores the current task's FPU state from memory if needed and clears `TIF_NEED_FPU_LOAD`.

## Control flow
- Validity requires two conditions: the current CPU's `fpu_fpregs_owner_ctx` must point at the task's `struct fpu`, and `fpu->last_cpu` must match the current CPU ID.
- `fpregs_restore_userregs()` rejects kernel threads and user workers, restores all non-PKRU user xstate from memory when the cached register file is not valid, updates ownership metadata, and clears the lazy-load thread flag.

## Dependencies
- `asm/fpu/xstate.h` for low-level restore helpers and feature masks.
- FPU tracepoints for activation/deactivation visibility.
- Thread flags and `x86_task_fpu(current)` conventions defined elsewhere in the FPU subsystem.

## Integration points
- Included by `core.c`, `regset.c`, and `signal.c` for the shared ownership model.
- Central to the lazy FPU restore path on return to userspace and before ptrace/signal operations.

## Risks
- These inline helpers encode the invariants for the whole FPU state machine; mistakes here cause stale-register reuse, missed restores, or corruption across context switches.
- PKRU is explicitly excluded from some restore paths, so consumers must honor that contract.

## Test/build signals
- Debug builds with `CONFIG_X86_DEBUG_FPU` and FPU tracepoints provide the best validation of ownership transitions.
- Runtime correctness shows up indirectly through stable signal handling, ptrace, and context switching under heavy FP use.
