# Research: sources/linux/arch/mips/include/uapi/asm/statfs.h

## Purpose
Defines the MIPS filesystem-statistics ABI layouts for `statfs` and `statfs64`, including native, large-file, and compat variants.

## Important APIs/Data Structures
Important items are `fsid_t`, `struct statfs`, `struct statfs64`, and `struct compat_statfs64`, all selected according to `_MIPS_SIM` and kernel/userspace naming rules.

## Control Flow
The header provides the base `statfs` layout, then specializes `statfs64` for 32-bit and 64-bit ABIs so syscall copyout code has the exact container shape expected by each userspace ABI.

## Dependencies
Depends on `linux/posix_types.h`, `linux/types.h`, and `asm/sgidefs.h`. It integrates with VFS statfs syscalls, compat dispatch, and libc wrappers.

## Integration Points
Referenced by filesystem-stat syscall implementations and by user-space tools that inspect mount and capacity information across native and compat ABIs.

## Risks
Like `stat.h`, this is frozen ABI. The 32-bit large-file variant removes historical junk on purpose, so altering types or padding would break struct size and field offsets seen by existing binaries.

## Test/Build Signals
Build signal is successful header export for each ABI. Runtime evidence comes from `statfs`/`fstatfs` tests, especially mixed 32/64-bit environments and compatibility syscalls on 64-bit kernels.
