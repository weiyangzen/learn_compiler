# Research: sources/linux/include/linux/syscalls.h

## Purpose
This header defines common Linux syscall declaration machinery, tracing metadata hooks, non-architecture-specific syscall prototypes, architecture/deprecated syscall prototypes, and kernel-internal `ksys_*` equivalents.

## Important APIs/Data Structures
Macro machinery includes `__MAP`, `__SC_DECL`, `__SC_LONG`, `__SC_CAST`, `__SC_TEST`, `SYSCALL_METADATA`, `SYSCALL_DEFINE0` through `SYSCALL_DEFINE6`, `SYSCALL_DEFINEx`, `__SYSCALL_DEFINEx`, `SC_ARG64`, `SC_VAL64`, and `SYSCALL32_DEFINE*`. With ftrace syscall support, it declares syscall enter/exit event classes and metadata. It also declares a large catalog of `sys_*` prototypes and internal helpers such as `ksys_read()`, `ksys_write()`, `ksys_sync()`, `ksys_mmap_pgoff()`, `ksys_ipc()`, `ksys_chown()`, `ksys_lchown()`, `ksys_personality()`, System V IPC `ksys_*` helpers, and socket option helpers.

## Control Flow
`SYSCALL_DEFINE*` expands into metadata, an ABI-visible `sys_*` symbol, a sign-extension wrapper `__se_sys*`, and an implementation body `__do_sys*`. The wrapper casts long arguments back to declared types, performs compile-time size checks, applies architecture linkage protection, and returns the implementation result. If `CONFIG_ARCH_HAS_SYSCALL_WRAPPER` is enabled, architecture-specific wrapper definitions replace the generic prototypes.

## Dependencies
The header forward-declares many syscall argument structures, then includes common type, AIO ABI, capability, signal, list, bug, semaphore, siginfo, unistd, quota, key, personality, and syscall trace headers. It also depends on architecture wrapper and linkage conventions.

## Integration Points
It is central to syscall implementation files, syscall tables, tracing/ftrace syscall metadata, error injection, compat syscall definitions, static analysis, and kernel-internal replacements for direct syscall calls.

## Risks
Macro-generated ABI wrappers are sensitive to argument width, sign extension, and architecture calling conventions. Prototypes should not be called directly from kernel code; `ksys_*` or lower internal helpers should be used instead. Deprecated and obsolete syscall declarations remain for architecture compatibility and must not be confused with preferred APIs.

## Test/Build Signals
Build signals include syscall implementation compilation, syscall table linkage, ftrace syscall metadata generation, compat builds, 32-bit split-argument builds, and architecture wrapper builds. Runtime signals include correct syscall argument passing, tracing events for syscall enter/exit, and ABI tests across native and compat userspace.
