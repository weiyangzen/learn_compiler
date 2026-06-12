# Research: sources/linux/arch/powerpc/lib/string_32.S

## Purpose
Implements the 32-bit PowerPC `__arch_clear_user` helper that zeros a user buffer and returns the number of bytes not cleared on fault. It is the performance-sensitive clear-user path for PPC32.

## Important APIs/Data Structures
`__arch_clear_user` is the only exported entry point. Important low-level mechanisms are `dcbz` cache-line zeroing, exception table fixups via `EX_TABLE`, and cache geometry constants derived from `L1_CACHE_BYTES` and `L1_CACHE_SHIFT`.

## Control Flow
The routine splits into short and long cases. Small lengths fall back to byte stores, while larger ranges align the pointer, clear leading words, zero full cache lines with `dcbz`, clear the trailing words/bytes, and jump to fixup labels on faults to compute the residual byte count.

## Dependencies
Depends on PowerPC assembly support headers, cache-line constants, and the kernel exception-table mechanism for fault recovery in user memory accesses.

## Integration Points
Used by the architecture usercopy layer after higher-level access validation. Its return convention feeds generic copy/clear fault accounting.

## Risks
`dcbz` assumes a cacheable destination and the file comments call that out explicitly. Fault fixup math is delicate, and any mismatch between cleared bytes and returned residual length would corrupt usercopy semantics.

## Test/Build Signals
The symbol is exported with `EXPORT_SYMBOL(__arch_clear_user)`. There is no standalone test in the listed files, so confidence comes from integration with generic usercopy callers.
