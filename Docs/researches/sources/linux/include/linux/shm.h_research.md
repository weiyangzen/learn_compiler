# Research: sources/linux/include/linux/shm.h

## Purpose
`shm.h` defines the small kernel-facing System V shared-memory hooks stored in task state and used for attach/exit handling. It also supplies stubs when System V IPC is disabled.

## Important APIs/data structures
- With `CONFIG_SYSVIPC`, `struct sysv_shm` contains `shm_clist`, the per-task list of attached System V shared memory.
- `do_shmat()` attaches a shared memory segment and returns the mapped address through an output pointer.
- `exit_shm()` performs per-task shared-memory cleanup.
- `shm_init_task(task)` initializes the task's `sysvshm.shm_clist`.
- Without `CONFIG_SYSVIPC`, `struct sysv_shm` is empty, `do_shmat()` returns `-ENOSYS`, and cleanup/init helpers are no-ops.

## Control flow
Task initialization calls `shm_init_task()`. A System V shared-memory attach path calls `do_shmat()` with segment ID, requested address, flags, output address, and alignment boundary. Task exit calls `exit_shm()` to detach or clean associated state. In non-SYSVIPC builds, these paths compile but do not perform shared-memory work.

## Dependencies
The header includes kernel types, `asm/page.h`, and `asm/shmparam.h`. It forward-declares `struct file` and `struct task_struct` and relies on `struct list_head` being available when `CONFIG_SYSVIPC` is enabled through included task or IPC contexts.

## Integration points
This header connects task lifecycle code, System V IPC implementation, architecture shared-memory alignment (`shmlba`), and memory mapping behavior. It is separate from tmpfs/shmem file-backed memory in `shmem_fs.h`.

## Risks
Code must handle `-ENOSYS` when System V IPC is disabled. The task list must be initialized before attach operations. Architecture-specific shared-memory alignment affects valid attach addresses.

## Test/build signals
Build signals include both `CONFIG_SYSVIPC=y` and disabled configurations. Runtime signals include `shmat` attach behavior, address alignment handling, task exit cleanup, and correct failure behavior on kernels without System V IPC.
