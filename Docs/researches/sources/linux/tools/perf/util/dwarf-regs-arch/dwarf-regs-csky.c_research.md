# Research: sources/linux/tools/perf/util/dwarf-regs-arch/dwarf-regs-csky.c

## Purpose

This file handles C-SKY DWARF register names and perf-register translation for both ABI v1 and ABI v2. C-SKY needs architecture-specific logic because register numbering and register names differ between ABIs.

## Important APIs and Data Structures

- `csky_dwarf_regs_table_abiv1[]` and `csky_dwarf_regs_table_abiv2[]` map DWARF register numbers to perf probe register strings.
- `__get_csky_regstr()` returns the register string for a DWARF number and ABI flag.
- `__get_csky_regnum()` performs reverse name lookup.
- `__get_dwarf_regnum_for_perf_regnum_csky()` maps UAPI `PERF_REG_CSKY_*` values to DWARF numbers using a two-column ABI table.

## Control Flow

The file forces inclusion of ABI v2 perf register definitions, then selects ABI behavior by testing `EF_CSKY_ABIV2` in ELF flags. Name lookup scans the selected table. Perf-register mapping indexes a static table where column 0 is ABI v1 and column 1 is ABI v2; unsupported registers use `-ENOENT` or zero-filled holes.

## Dependencies

It depends on `errno.h`, `stddef.h`, `dwarf-regs.h`, the C-SKY UAPI perf register header, and ELF C-SKY ABI flags.

## Integration Points

`dwarf-regs.c` delegates `EM_CSKY` name and number queries to `__get_csky_regstr()`, `__get_csky_regnum()`, and `__get_dwarf_regnum_for_perf_regnum_csky()`. The outputs are used by probe syntax and libdw variable/register matching.

## Risks

The translation table has unsupported TODO entries for several special registers. The invalid-index check uses `perf_regnum > ARRAY_SIZE(...)`, so `perf_regnum == ARRAY_SIZE(...)` would index one past the table; callers normally pass UAPI enum values, but this boundary is fragile. Zero is also used as a sentinel for unsupported entries, requiring special care for valid DWARF register 0.

## Test and Build Signals

Build must see C-SKY UAPI definitions and `EF_CSKY_ABIV2`. Tests should exercise ABI v1/v2 name lookup, reverse lookup, boundary perf register values, and unsupported special registers returning `-ENOENT`.
