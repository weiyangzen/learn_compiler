# Research: sources/linux/arch/powerpc/platforms/cell/spu_syscalls.c

## Purpose
- Implements user-visible `spu_create` and `spu_run` syscalls as a thin indirection layer onto `spufs`.
- Lets `spufs` be built modularly by storing a registered callback table instead of linking syscall bodies directly.

## Important APIs/Data Structures
- `static struct spufs_calls *spufs_calls`: RCU-protected callback table.
- `spufs_calls_get()` / `spufs_calls_put()`: acquire/release helpers that optionally take module references when `CONFIG_SPU_FS_MODULE` is enabled.
- `SYSCALL_DEFINE4(spu_create, ...)` and `SYSCALL_DEFINE3(spu_run, ...)`.
- Registration API: `register_spu_syscalls()` and `unregister_spu_syscalls()`.

## Control Flow
- `spu_create` resolves the callback table, validates affinity neighbor FDs when `SPU_CREATE_AFFINITY_SPU` is set, then calls `create_thread`.
- `spu_run` resolves the callback table, validates the passed FD, then calls `spu_run`.
- Coredump helper wrappers delegate ELF extra-note size/write queries back into `spufs`.
- `notify_spus_active()` forwards scheduler wake requests if the callback table is present.

## Dependencies
- Requires `struct spufs_calls` from `<asm/spu.h>`.
- Uses RCU APIs and module refcounting to support both built-in and module configurations.
- Uses `fd` helper classes/macros from modern VFS syscall infrastructure.

## Integration Points
- `inode.c` registers `&spufs_calls` at module init and unregisters it at exit.
- Userland enters the SPU filesystem machinery through these syscalls rather than calling `inode.c` or `run.c` directly.
- ELF coredump plumbing in generic binfmt code reaches `spufs_coredump_extra_notes_*()` through these wrappers.

## Risks
- Registration is single-owner only; a second registration returns `-EBUSY`.
- The unregister path assumes matching owners and uses `synchronize_rcu()`, so misuse can cause assertion failures or teardown stalls.
- When the callback table is absent, syscalls fail with `-ENOSYS`, which is a deliberate module-loading behavior but easy to misdiagnose.

## Test/Build Signals
- Compiled outside `spufs/Makefile`, but runtime success depends on `spufs` registering its callback table.
- `CONFIG_SPU_FS_MODULE` changes lifetime semantics by enabling explicit module pinning in the get/put helpers.
