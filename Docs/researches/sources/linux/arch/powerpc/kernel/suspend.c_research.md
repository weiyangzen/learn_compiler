# Research: sources/linux/arch/powerpc/kernel/suspend.c

## Purpose
Provides the PowerPC architecture-specific `pfn_is_nosave()` helper used by suspend/hibernate code to exclude the linker-defined `.nosave` memory range from snapshots.

## Important APIs/data structures
- `pfn_is_nosave(unsigned long pfn)`: compares a PFN against `__nosave_begin` and `__nosave_end`.
- Uses linker symbols:
  `__nosave_begin`, `__nosave_end`.

## Control flow
- Converts the linker symbol addresses into page frame numbers.
- Rounds the end symbol up to a page boundary.
- Returns whether the input PFN lies in the half-open `[begin, end)` nosave range.

## Dependencies
- `asm/sections.h` for linker symbols.
- `asm/page.h` page size helpers.
- Generic suspend/hibernate code which calls this hook.

## Integration points
- Snapshot code uses this helper to avoid saving memory sections that must survive or are not meaningful to restore.

## Risks
- Entire behavior depends on correct linker placement of `.nosave`; a mismatch between section intent and symbols would hide or wrongly include pages in the suspend image.

## Test/build signals
- Build signals:
  tiny architecture helper with no configuration branching.
- Useful validation:
  suspend/hibernate image generation on systems that rely on `.nosave` sections and direct inspection of PFN classification around the symbol boundaries.
