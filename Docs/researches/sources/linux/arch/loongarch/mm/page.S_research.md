# Research: sources/linux/arch/loongarch/mm/page.S

## Purpose
This assembly file provides optimized page-sized memory primitives for LoongArch: `clear_page` and `copy_page`.

## Important APIs/data structures
- `clear_page(void *page)`.
- `copy_page(void *to, void *from)`.
- Both are exported symbols used by generic MM fast paths.

## Control flow
- `clear_page` computes the end address from `PAGE_SHIFT`, then writes zero in unrolled groups of sixteen machine words until the page is complete.
- `copy_page` similarly computes the end address, loads sixteen machine words from the source in an unrolled pipeline, and stores them to the destination.
- Both routines return via `jr ra` with no stack frame.

## Dependencies
- LoongArch assembler macros from `asm/asm.h` and register aliases from `asm/regdef.h`.
- Page size constants from `asm/page.h`.

## Integration points
- Used by the core page allocator, copy-on-write, and zero-page preparation logic.
- Exported for other kernel components needing architecture page primitives.

## Risks
- These routines assume alignment and exact page-size semantics; any mismatch with `PAGE_SHIFT` or calling conventions would corrupt memory.
- They are hand-unrolled assembly, so maintenance changes are easy to get wrong and hard to validate by inspection.

## Test/build signals
- Build signal: exported `clear_page` and `copy_page`.
- Runtime signal: allocator zeroing and page-copy operations should behave correctly under stress without alignment faults or data corruption.
