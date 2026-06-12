# Research: sources/linux/fs/proc/internal.h

## Purpose
Defines procfs-private data structures, helpers, and cross-file declarations shared by the proc root, generic entries, PID directories, proc net, sysctl, namespace, and task memory-map implementations.

## Important APIs/data structures
`struct proc_dir_entry` is the in-memory proc tree node with operation pointers, refcounts, rb-tree children, permissions, flags, and inline names. `struct proc_inode` extends VFS inodes with PID, sysctl, namespace, and proc entry state. Helpers include `PROC_I()`, `PDE()`, `proc_pid()`, `get_proc_task()`, `pde_get()`, `is_empty_pde()`, `pde_force_lookup()`, and `proc_splice_unmountable()`. `struct proc_maps_private` and `struct proc_maps_locking_ctx` are shared by task memory-map readers.

## Control flow
The header has little runtime flow, but it establishes compile-time routing between proc subsystems. Configuration guards replace unavailable proc-net, proc-sysctl, and proc-tty initialization with no-op stubs. Mapcount helpers select precise or average folio accounting depending on `CONFIG_PAGE_MAPCOUNT`.

## Dependencies
Depends on procfs, proc namespace, refcount/spinlock/atomic primitives, binfmt and coredump definitions, scheduler task APIs, and memory-management types.

## Integration points
All listed proc files include this header when they need `PDE()` access, proc inode state, proc root symbols, PID helpers, or shared task-map operation declarations. It is the private contract between `inode.c`, `generic.c`, `base.c`, `root.c`, `proc_sysctl.c`, `proc_net.c`, and `task_mmu.c`/`task_nommu.c`.

## Risks
`struct proc_dir_entry` and `struct proc_inode` are central lifetime objects; changing fields affects unregister, inode eviction, sysctl invalidation, namespace symlinks, and proc-net lookup. Mapcount helper misuse can report misleading memory statistics, and some helpers are only valid under specific config options.

## Test/build signals
Build signals are broad: nearly every procfs object file depends on this header. Useful coverage includes `CONFIG_PROC_SYSCTL`, `CONFIG_NET`, `CONFIG_TTY`, `CONFIG_NUMA`, `CONFIG_PER_VMA_LOCK`, and page-mapcount variants. Runtime signals are stable proc entry lookup/removal, PID dentry invalidation, and consistent `/proc/<pid>/maps` behavior.
