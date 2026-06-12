# Research: sources/linux/arch/sparc/kernel/systbls.h

## Purpose
This header centralizes SPARC syscall-related declarations shared across C and assembly-adjacent code. It declares architecture-specific syscall entry points, compat syscall helpers, signal-return hooks, and user-trap functions that must line up with generated syscall tables.

## Important APIs/data structures
- Common declarations: `sys_getpagesize`, `sys_sparc_pipe`, `sys_nis_syscall`, `sys_getdomainname`, `do_rt_sigreturn`, `sys_mmap`, `sparc_breakpoint`.
- SPARC32-specific declarations: `sys_mmap2`, `sys_sparc_remap_file_pages`.
- SPARC64-specific declarations: `sys_sparc_ipc`, `sparc64_personality`, `sys64_munmap`, `sys64_mremap`, `sys_utrap_install`, `sys_memory_ordering`, `sparc64_set_context`, `sparc64_get_context`.
- Compat declarations for SPARC64: `compat_sys_truncate64`, `compat_sys_ftruncate64`, `compat_sys_*stat64`, `compat_sys_pread64`, `compat_sys_pwrite64`, `compat_sys_readahead`, `compat_sys_fadvise64*`, `compat_sys_sync_file_range`, `compat_sys_fallocate`.
- Forward declaration: `struct compat_stat64`.

## Control flow
- No runtime logic; this header constrains symbol prototypes and the compile-time contract between syscall table generation, C implementations, and assembly stubs.

## Dependencies
- Generic Linux signal, compat, and type headers.
- SPARC user-trap types from `<asm/utrap.h>`.

## Integration points
- Included by architecture syscall implementation files such as `sys_sparc32.c`, `sys_sparc_32.c`, and `sys_sparc_64.c`.
- The declared names correspond to entries emitted by generated syscall-table headers consumed in `systbls_32.S` and `systbls_64.S`.

## Risks
- Duplicate or stale declarations here would desynchronize assembly/C ABI expectations.
- The header mixes 32-bit, 64-bit, and compat declarations, so Kconfig and preprocessor guards are important to prevent wrong-mode visibility.

## Test/build signals
- Build signal is type-checking across all syscall implementation units.
- Changes here usually break build quickly if prototypes drift from definitions or generated tables.
