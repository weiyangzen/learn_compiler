# Research: sources/linux/arch/s390/include/uapi/asm/statfs.h

## Purpose
This header defines the s390 ABI layouts for filesystem-stat structures, including both native-width and 64-bit block-count variants.

## Important APIs/data structures
It exports `fsid_t`, `struct statfs`, and `struct statfs64`. The file comment explains why the architecture cannot reuse the generic header: the native s390 `statfs` mixes integer widths in a way the generic definition does not match.

## Control flow
There is no runtime logic. Filesystem-stat syscalls fill one of these structures and hand it to userspace, which interprets the mixed-width fields exactly as declared.

## Dependencies
The header depends on `<linux/types.h>` when `__KERNEL_STRICT_NAMES` is not set, primarily for `__kernel_fsid_t`.

## Integration points
It integrates with `statfs`/`fstatfs` syscall wrappers, libc, and filesystem utilities that need a stable s390-specific view of filesystem capacity and feature flags.

## Risks
The main risk is width mismatch. The file exists precisely because generic layouts are not safe for this architecture, so consumers must use the s390 definitions rather than assuming generic Linux `statfs` packing.

## Test/build signals
There are no tests in the file. Correctness is reflected in stable syscall ABI behavior and successful inclusion by userland and kernel compatibility code.
