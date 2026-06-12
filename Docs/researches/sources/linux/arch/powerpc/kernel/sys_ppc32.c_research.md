# Research: sources/linux/arch/powerpc/kernel/sys_ppc32.c

## Purpose
Defines PowerPC-specific 32-bit syscall wrappers for cases where 64-bit arguments are packed into register pairs and generic syscall argument mapping is insufficient.

## Important APIs/data structures
- Wrapper macros:
  `PPC32_SYSCALL_DEFINE4/5/6`, mapped to native or compat syscall definitions depending on `CONFIG_PPC32`.
- Syscall wrappers:
  `ppc_pread64`, `ppc_pwrite64`, `ppc_readahead`, `ppc_truncate64`, `ppc_ftruncate64`, `ppc32_fadvise64`, `ppc_sync_file_range2`, and on PPC32 `ppc_fallocate`.
- Utility:
  `merge_64()` combines the split 32-bit halves into 64-bit offsets/lengths.

## Control flow
- Each wrapper ignores register placeholders inserted by PowerPC calling convention constraints, reconstructs the intended 64-bit offset or length, and forwards to the corresponding `ksys_*` helper.
- The file itself has no dispatch logic; it exists so the syscall table can point to wrappers with the correct ABI-specific argument decoding.

## Dependencies
- Generic VFS and syscall backends such as `ksys_pread64()`, `ksys_sync_file_range()`, `ksys_fallocate()`.
- PowerPC syscall table generation and compat configuration.

## Integration points
- Referenced by generated PowerPC syscall tables for 32-bit ABIs and compat execution on 64-bit kernels.
- Complements `syscall.c`, which performs dispatch, and `syscalls.c`, which provides other PowerPC-specific syscall implementations.

## Risks
- Any mismatch between syscall table expectations and wrapper signatures would silently corrupt offsets or lengths.
- The placeholder register arguments are easy to misread, which makes maintenance error-prone.

## Test/build signals
- Build signals:
  dual use on native PPC32 and compat-on-PPC64 through macro remapping.
- Useful validation:
  large-offset file I/O, `sync_file_range`, `truncate`, and `fallocate` from 32-bit userspace on both 32-bit and 64-bit kernels.
