# Research: sources/linux/arch/xtensa/include/uapi/asm/mman.h

## Purpose
- Defines Xtensa's userspace-visible memory-protection, mmap, msync, mlock, and madvise constants.

## Important APIs/Data Structures
- Protection flags such as `PROT_*` and `PKEY_*`.
- Mapping flags including `MAP_FIXED`, `MAP_ANONYMOUS`, `MAP_GROWSDOWN`, `MAP_HUGETLB`, and Xtensa-carried compatibility values like `MAP_AUTOGROW`.
- Synchronization and advisory constants such as `MS_*`, `MCL_*`, and `MADV_*`.

## Control Flow
- This header is declarative ABI surface; kernel and libc users must agree on these numeric flags when issuing `mmap`, `mprotect`, `mlock`, and `madvise` syscalls.

## Dependencies
- No strong local dependencies beyond standard userspace type visibility.

## Integration Points
- Consumed directly by libc, dynamic loaders, and application code targeting Xtensa Linux.

## Risks
- These values are ABI-frozen; accidental renumbering causes kernel/userspace semantic mismatches that compile cleanly but fail at runtime.

## Test/Build Signals
- Build signal is consistent userspace header export and correct flag handling in memory-management syscalls.
