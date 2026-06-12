# Research: sources/linux/include/uapi/asm-generic/statfs.h

## Purpose
This header defines generic filesystem statistics structures returned by `statfs()` and `fstatfs()` families. It standardizes `struct statfs`, `struct statfs64`, and `struct compat_statfs64` for userspace ABI.

## Important APIs and Data Structures
`__statfs_word` selects the word type used by many fields: `__kernel_long_t` on 64-bit and `__u32` on most 32-bit platforms unless overridden. `struct statfs` contains filesystem type, block size, block counts, file counts, filesystem id, name length, fragment size, flags, and spare fields. `struct statfs64` widens count fields to `__u64`, while `struct compat_statfs64` fixes word fields at 32 bits for compatibility calls.

## Control Flow
The header uses preprocessor conditionals to select `__statfs_word` and optional packing attributes. `ARCH_PACK_STATFS64` and `ARCH_PACK_COMPAT_STATFS64` allow architectures to suppress tail padding for ABI compatibility.

## Dependencies
It includes `linux/types.h` for fixed-width UAPI types, `__kernel_fsid_t`, `__kernel_long_t`, and `__BITS_PER_LONG`.

## Integration Points
The structures are used by `statfs`, `fstatfs`, `statfs64`, and `fstatfs64` syscall variants and their compat paths. Filesystem implementations provide internal statistics that VFS converts into these UAPI layouts.

## Risks
Field size, signedness, and packing are ABI-sensitive. The header notes that 64-bit and 32-bit platforms differ in both size and signedness of `__statfs_word`. Architecture overrides must preserve historical userspace expectations, especially for ARM, IA64, x86_64 compat, S390x, and MIPS-like special cases.

## Test and Build Signals
Signals include statfs syscall tests on 32-bit, 64-bit, and compat ABIs; structure size/offset checks; filesystem tests for large capacity values; and architecture UAPI builds that validate packing macros.
