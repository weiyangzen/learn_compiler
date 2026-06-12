# Research: sources/linux/include/linux/sched/task.h

## Purpose
Declares task lifetime, fork/clone, exit, wait, reference-counting, stack VM area, and task lock interfaces shared between scheduler and process management.

## Important APIs/Data Structures
Key items are `CLONE_LEGACY_FLAGS`, `struct kernel_clone_args`, `tasklist_lock`, `mmlist_lock`, `init_thread_union`, `init_task`, `sched_fork()`, `sched_cgroup_fork()`, `sched_cancel_fork()`, `sched_post_fork()`, `sched_dead()`, `kernel_clone()`, `copy_process()`, `create_io_thread()`, `fork_idle()`, `kernel_thread()`, `user_mode_thread()`, `kernel_wait4()`, `free_task()`, `sched_exec()`, `get_task_struct()`, `tryget_task_struct()`, `put_task_struct()`, `put_task_struct_many()`, `put_task_struct_rcu_user()`, `release_thread()`, `task_stack_vm_area()`, `task_lock()`, and `task_unlock()`.

## Control Flow
Clone arguments collect all fork inputs into one structure. Fork paths call scheduler pre/post hooks and architecture `copy_thread()`. Task references increment `usage`; final `put_task_struct()` usually defers destruction through RCU so freeing happens safely outside conflicting contexts. `task_lock()` serializes access to many mutable task-owned resources and nests inside tasklist read locking.

## Dependencies
Includes RCU, refcount, scheduler, and uaccess headers; depends on cgroup/css types, architecture task/thread structures, VMAP stack configuration, and PREEMPT_RT destruction constraints.

## Integration Points
Used by fork/exit/exec/wait implementations, scheduler class setup, procfs, cgroups, idle task creation, kernel threads, and task lifetime management.

## Risks
Reference underflow or bypassing `put_task_struct()` can leak or prematurely free tasks. Lock nesting around `task_lock()` and `tasklist_lock` is constrained. Deferred RCU destruction shares `task->rcu` with other lifetime mechanisms and depends on usage references.

## Test/Build Signals
Build with cgroups, VMAP_STACK, dynamic task_struct, and arch exit-thread variants. Runtime signals include fork/exit stress, kernel thread creation, task refcount debugging, and lockdep for tasklist/task_lock nesting.
