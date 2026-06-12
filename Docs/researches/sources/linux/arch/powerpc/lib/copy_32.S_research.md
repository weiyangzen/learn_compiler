# Research: sources/linux/arch/powerpc/lib/copy_32.S

## Purpose
This file contains 32-bit PowerPC implementations of `memset`, `memcpy`, `memmove`, and the low-level `__copy_tofrom_user` routine, including optimized cache-aware paths and fault recovery.

## Important APIs/Data Structures
Exported symbols include `memset16`, `memset`, `memcpy`, `memmove`, `backwards_memcpy`, and `__copy_tofrom_user`. Important internal constructs are the `COPY_16_BYTES*` macros, `patch_site` hooks for early boot code-patching of nocache branches, and exception-table handlers that classify read versus write faults.

## Control Flow
`memset` and `memcpy` start with short-length handling and then branch into cacheline loops that use `dcbz` and `dcbt` once cache is considered active. `memmove` detects overlap and falls back to `backwards_memcpy` when required. `generic_memcpy` handles the conservative non-cache-zeroing path. `__copy_tofrom_user` aligns the destination, copies cacheline-sized chunks with exception coverage, then handles remaining words and bytes. Fault handlers compute the remaining byte count; on read faults they attempt bytewise completion, and on 4 KiB-aligned copies there is a dedicated `.Lcopy_page_4K` fast path with abort fallback.

## Dependencies
It depends on PowerPC assembly helpers, cache macros, KASAN symbol wrappers, and code-patching support from `asm/code-patching-asm.h`.

## Integration Points
This file backs the standard C library-style memory operations on 32-bit PowerPC and supplies the architecture user-copy primitive for generic uaccess code.

## Risks
The cache-optimized paths assume cacheable destinations and valid runtime patching of the early-boot branch sites. The user-copy path is especially delicate because it mixes performance optimizations with exact partial-fault reporting.

## Test/Build Signals
The makefile includes this object only for `CONFIG_PPC32`. KASAN-aware exports are present, and the branch patch sites imply coordination with machine initialization rather than standalone local tests.
