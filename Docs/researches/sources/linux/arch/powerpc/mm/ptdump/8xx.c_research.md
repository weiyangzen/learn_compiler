# Research: sources/linux/arch/powerpc/mm/ptdump/8xx.c

## Purpose
- Defines the page-table flag decoder used by the generic ptdump walker when building for PPC 8xx.
- Specializes how page-protection bits should be rendered in debug output for 8xx page tables.

## Important APIs/Data Structures
- `flag_array[]` maps 8xx-specific PTE bits such as `_PAGE_HUGE` or `_PAGE_SPS`, `_PAGE_RO`, `_PAGE_NA`, `_PAGE_EXEC`, and cache attributes into printable strings.
- `pg_level[5]` publishes the per-level flag tables expected by `ptdump.c`.

## Control Flow
- There is no runtime control logic beyond static initialization: the generic ptdump walker consults `pg_level[level].flag` and formats ranges using this architecture-specific decoder.
- The code handles a page-size build variant with `CONFIG_PPC_16K_PAGES` by choosing whether `huge` is derived from `_PAGE_HUGE` or `_PAGE_SPS`.

## Dependencies
- Consumed by `ptdump.c` through the shared `pg_level` extern declared in `ptdump.h`.
- Depends on 8xx PTE bit definitions from `<linux/pgtable.h>`.

## Integration Points
- Selected by `ptdump/Makefile` only for `CONFIG_PPC_8xx` builds.
- Works only in combination with the common walker in `ptdump.c`; on its own it contributes just static metadata.

## Risks
- If flag-to-string mappings drift away from actual 8xx PTE semantics, ptdump output becomes misleading even though the system still runs.
- Because the file is data-only, regressions are easy to miss unless someone actively inspects debugfs output.

## Test/Build Signals
- Build selection is explicit in `ptdump/Makefile` under `obj-$(CONFIG_PPC_8xx)`.
- The file has no logging or tests; the main signal is accurate `/sys/kernel/debug/kernel_page_tables` output on 8xx systems.
