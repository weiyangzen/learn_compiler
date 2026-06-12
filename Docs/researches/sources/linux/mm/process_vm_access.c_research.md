# Research: sources/linux/mm/process_vm_access.c

## Purpose

`process_vm_access.c` implements the `process_vm_readv` and `process_vm_writev` system calls. These calls copy bytes directly between the calling process and another process using local and remote iovec arrays, permission checks, and remote page pinning.

## Important APIs and Data Structures

- System calls: `process_vm_readv` and `process_vm_writev`.
- Main helpers: `process_vm_rw()`, `process_vm_rw_core()`, `process_vm_rw_single_vec()`, and `process_vm_rw_pages()`.
- Uses `struct iovec`, `struct iov_iter`, `struct page **`, `struct mm_struct`, and `struct task_struct`.
- Limits: `PVM_MAX_KMALLOC_PAGES`, `PVM_MAX_USER_PAGES`, and `PVM_MAX_PP_ARRAY_COUNT`.

## Control Flow

The syscall wrappers call `process_vm_rw()` with `vm_write` set for write or clear for read. `process_vm_rw()` rejects nonzero flags, imports the local iovec into an `iov_iter`, imports the remote iovec array from userspace, and delegates to `process_vm_rw_core()`.

`process_vm_rw_core()` sizes the temporary page-pointer array based on the largest remote iovec range. It uses a small stack array when possible and a bounded `kmalloc()` allocation otherwise. It finds the target task with `find_get_task_by_vpid()` and obtains its `mm` through `mm_access()` using ptrace attach credentials, mapping `-EACCES` to `-EPERM`.

Each remote vector is processed by `process_vm_rw_single_vec()`. That helper calculates the page range, pins remote pages with `pin_user_pages_remote()` under `mmap_read_lock()`, copies bytes with `process_vm_rw_pages()`, advances through the remote address space, and unpins pages with `unpin_user_pages_dirty_lock()`, marking pages dirty for remote writes.

`process_vm_rw_pages()` walks pinned pages and copies page by page using `copy_page_to_iter()` for reads or `copy_page_from_iter()` for writes. It returns `-EFAULT` when a partial copy occurs while the local iterator still has data.

## Dependencies

The file depends on iovec import helpers, task lookup, ptrace permission checks, `mm_access()`, remote GUP pinning, highmem-safe page copy iterators, slab allocation, and syscall definitions. It also uses `in_compat_syscall()` when importing remote iovecs.

## Integration Points

The public integration points are the two syscalls. Security integrates through ptrace access mode `PTRACE_MODE_ATTACH_REALCREDS`. Memory management integrates through `pin_user_pages_remote()`, `mmap_read_lock()`, and dirty unpin handling. Userspace ABI behavior is shaped by partial-copy semantics: if any bytes were copied, the function returns the copied byte count instead of the later error.

## Risks

Remote memory can change while copying, so every remote range must be pinned in bounded batches. Permissions are sensitive; weakening the `mm_access()` mode would expose cross-process memory. Write paths must pass `FOLL_WRITE` and dirty pages on unpin to avoid lost modifications. Large iovec ranges are intentionally bounded to at most two pages of page-pointer storage, so changes to limits affect memory pressure and copy granularity. Partial-copy behavior must preserve syscall ABI expectations.

## Test and Build Signals

Relevant tests should cover read and write syscalls, invalid flags, invalid local or remote iovecs, nonexistent PID, permission denial, partial copies, zero-length vectors, remote addresses crossing page boundaries, and dirtying behavior for writes. Build signals include syscall table wiring and compat iovec import behavior.
