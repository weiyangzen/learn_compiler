# Research: sources/linux/include/linux/capability.h

## Purpose
Defines kernel capability sets and helper APIs for checking, combining, and converting Linux capabilities in user namespaces and filesystem contexts.

## Important APIs/Data Structures
`kernel_cap_t` wraps a 64-bit capability bitmap. `struct cpu_vfs_cap_data` stores file capabilities in CPU endian form. Macros define full, empty, filesystem, NFSD, and valid capability sets. Helpers raise/lower/test bits, combine/intersect/drop sets, test subsets, and check privilege through `capable()` and namespace-aware variants.

## Control Flow
Inline capability-set operations manipulate bitmaps directly. Under `CONFIG_MULTIUSER`, privilege checks are external; without it, stubs always return true. Specialized helpers fall back from newer caps to `CAP_SYS_ADMIN`.

## Dependencies
Includes UAPI capability definitions, uid/gid types, and bit helpers.

## Integration Points
Used by security checks, filesystem permission logic, file capability xattr handling, BPF/perf/checkpoint-restore authorization, and user namespace code.

## Risks
Non-multiuser stubs intentionally permit all checks. Capability masks must track `CAP_LAST_CAP`; wrong masks can grant or deny privileges incorrectly.

## Test/Build Signals
Tests should cover namespace capability checks, file capability parsing/conversion, fallback helpers, and builds with and without `CONFIG_MULTIUSER`.
