# Research: sources/linux/arch/powerpc/lib/string_64.S

## Purpose
Implements the 64-bit PowerPC `__arch_clear_user` helper with separate short, medium, and long clearing strategies. It is tuned for PPC64 cache geometry and fault recovery semantics.

## Important APIs/Data Structures
Important entry point is `_GLOBAL_TOC(__arch_clear_user)`. The file also uses local error macros (`err1`, `err2`, `err3`), `ppc64_caches` metadata, `dcbz`, and exception-table fixups to recover from user faults while reporting uncopied bytes.

## Control Flow
The function first aligns the destination, then chooses between `.Lshort_clear`, `.Lmedium_clear`, and `.Llong_clear`. Long clears align to cache blocks and use `dcbz`; medium clears write 32-byte chunks with `std`; all fault edges funnel through fixup labels that degrade to byte stores and eventually return the remaining count.

## Dependencies
Depends on PPC64 assembly macros, TOC-aware symbol access, `asm-offsets` cache metadata, and exception-table infrastructure.

## Integration Points
This helper underpins PPC64 usercopy zeroing after callers have already done `access_ok()`. The TOC form and exported symbol make it callable from generic kernel code.

## Risks
The implementation mixes alignment logic, dynamic cache sizing, and multi-stage fault recovery, so regression risk is concentrated in rare alignment/fault paths. The long-clear fast path also assumes the `dcbz` behavior matches the target cache block size information.

## Test/Build Signals
The file exposes `__arch_clear_user` with `EXPORT_SYMBOL`. There is no dedicated self-test in the provided subset.
