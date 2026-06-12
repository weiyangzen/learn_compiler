# Research: sources/linux/arch/powerpc/mm/ptdump/shared.c

## Purpose
- Defines the shared non-8xx, non-Book3S64 page-table flag decoder used by the generic ptdump walker on several PowerPC MMU families.
- Supplies a common printable interpretation of basic read/write/exec, coherency, cache, and special-page bits.

## Important APIs/Data Structures
- `flag_array[]` maps common PTE bits like `_PAGE_READ`, `_PAGE_WRITE`, `_PAGE_EXEC`, `_PAGE_PRESENT`, `_PAGE_COHERENT`, `_PAGE_GUARDED`, and `_PAGE_SPECIAL` into strings.
- `pg_level[5]` publishes that table for the generic walker.

## Control Flow
- Like the other decoder-only files, it has no active runtime algorithm; `ptdump.c` consumes the static tables when printing grouped ranges.

## Dependencies
- Selected by `ptdump/Makefile` for 44x, E500, and Book3S32 builds.
- Depends on PowerPC page-table bit definitions and the shared `ptdump.h` structures.

## Integration Points
- Acts as the default flag vocabulary for several MMU families that do not need the special 8xx or Book3S64 decoders.

## Risks
- The main risk is stale observability: new or repurposed PTE bits will not show up unless this table is updated.

## Test/Build Signals
- Successful linkage of the ptdump build and readable `kernel_page_tables` output on supported MMU families are the practical signals.
