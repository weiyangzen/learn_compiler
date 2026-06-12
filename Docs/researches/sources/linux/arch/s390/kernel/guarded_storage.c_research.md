# Research: sources/linux/arch/s390/kernel/guarded_storage.c

## Purpose
Implements task-level management for the s390 guarded-storage facility, including the `s390_guarded_storage` syscall and support for cross-thread guarded-storage broadcast state.

## Important APIs/Data Structures
- `guarded_storage_release(struct task_struct *tsk)`: frees both active and broadcast control blocks on task teardown.
- Internal commands: `gs_enable()`, `gs_disable()`, `gs_set_bc_cb()`, `gs_clear_bc_cb()`, `gs_broadcast()`.
- `gs_load_bc_cb(struct pt_regs *regs)`: consumes a pending broadcast control block when the thread returns through the entry path.
- `SYSCALL_DEFINE2(s390_guarded_storage, int command, struct gs_cb __user *gs_cb)`: the userspace ABI.
- `current->thread.gs_cb` and `current->thread.gs_bc_cb`: per-thread pointers to active and deferred guarded-storage control blocks.

## Control Flow
- `GS_ENABLE` lazily allocates a zeroed control block, seeds `gsd`, enables the guarded-storage control bit in CR2, loads the block, and records it on the current thread.
- `GS_DISABLE` clears the thread pointer, disables the CR2 bit, and frees the active block.
- Broadcast control-block setup copies a userspace `gs_cb` into `thread.gs_bc_cb`; later `gs_load_bc_cb()` atomically swaps it into the active slot and sets the CPU control bit.
- `GS_BROADCAST` iterates sibling threads under `tasklist_lock`, tags them with `TIF_GUARDED_STORAGE`, and kicks them so the deferred load happens on their return path.
- Unsupported hardware returns `-EOPNOTSUPP`, unknown commands return `-EINVAL`, and bad user copies return `-EFAULT`.

## Dependencies
- Uses `asm/guarded_storage.h` for `struct gs_cb`, load/save helpers, and command constants.
- Integrates with scheduler/thread flags, preemption control, signal/entry handling, and userspace copy helpers.
- Includes `entry.h` because deferred broadcast loads are tied to the architecture return path.

## Integration Points
- Userspace interacts only through the `s390_guarded_storage` syscall.
- Context-switch and signal/return-to-user logic consume `TIF_GUARDED_STORAGE` and call `gs_load_bc_cb()` elsewhere in the architecture code.
- Task teardown must invoke `guarded_storage_release()` to avoid leaking per-thread control blocks.

## Risks
- CR2 manipulation and pointer updates happen under `preempt_disable()`; widening these critical sections incorrectly would hurt latency, while removing them would risk loading the wrong CPU state.
- Broadcast semantics depend on thread flags and kicks; a missed wakeup leaves stale deferred state.
- Userspace-provided control blocks are trusted only after copy, but semantic validation of their contents is minimal in this file.

## Test/Build Signals
- The syscall and teardown hooks are the primary integration signals.
- Runtime validation would involve enabling guarded storage, broadcasting to sibling threads, and observing correct lazy activation.
- There are no dedicated tests in the file; misbehavior likely appears as incorrect userspace facility state or leaked kernel allocations.
