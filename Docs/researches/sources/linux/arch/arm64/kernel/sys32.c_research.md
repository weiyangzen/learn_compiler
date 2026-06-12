# Research: sources/linux/arch/arm64/kernel/sys32.c

## Purpose
- Implements the AArch32 compat syscall wrappers and builds the 32-bit compat syscall table.
- Adapts legacy 32-bit argument packing and old ABI quirks onto generic kernel helpers.

## Important APIs/Data Structures
- `COMPAT_SYSCALL_DEFINE*` wrappers cover `statfs64`, `fstatfs64`, `mmap2`, large-file pread/pwrite/truncate/readahead/fadvise/sync_file_range/fallocate`.
- `compat_sys_call_table[]` is populated from `asm/syscall_table_32.h`.
- The `arg_u32p` and `arg_u64` macros reconstruct 64-bit quantities from compat register pairs with endian awareness.

## Control Flow
- `aarch32_statfs64` and `aarch32_fstatfs64` apply the historical OABI size fixup from `88` to `84`.
- `aarch32_mmap2` validates 4K-based offset alignment, shifts to kernel `PAGE_SHIFT`, and calls `ksys_mmap_pgoff`.
- Remaining wrappers reconstruct split 64-bit arguments and forward to generic `ksys_*` helpers.
- As in the native table, macros first declare wrapper prototypes and then build the dispatch array with `__arm64_sys_ni_syscall` as the default.

## Dependencies
- Depends on `linux/compat.h`, compat syscall definitions, and generated `asm/syscall_table_32.h`.
- Shares `__arm64_sys_ni_syscall` from `sys.c`.

## Integration Points
- Used by `do_el0_svc_compat()` in `syscall.c`.
- Preserves Linux arm32 userspace ABI quirks while executing on an arm64 kernel.

## Risks
- Compat argument reassembly is easy to get wrong on endianness boundaries.
- The OABI statfs quirk is intentionally non-obvious; removing it would break legacy binaries that accidentally depend on arm behavior.
- `mmap2` alignment conversion must stay consistent with both 4K compat ABI units and the kernel page size.

## Test/Build Signals
- Separate compat syscall table size `__NR_compat32_syscalls` is a concrete build-time ABI boundary.
- The wrappers are thin, so regressions tend to appear as userspace ABI mismatches rather than internal kernel failures.
