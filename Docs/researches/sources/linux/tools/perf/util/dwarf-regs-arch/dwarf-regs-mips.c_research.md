# Research: sources/linux/tools/perf/util/dwarf-regs-arch/dwarf-regs-mips.c

## Purpose

This file maps MIPS perf register numbers to DWARF register numbers, including the special program-counter mapping.

## Important APIs and Data Structures

- `__get_dwarf_regnum_for_perf_regnum_mips(int perf_regnum)` is the exported helper.
- It uses `PERF_REG_MIPS_MAX` and `PERF_REG_MIPS_PC` from the MIPS UAPI perf register header.

## Control Flow

`PERF_REG_MIPS_PC` is translated explicitly to DWARF register `37`. Other valid register numbers are returned unchanged. Negative and out-of-range values return `-ENOENT`.

## Dependencies

It depends on `errno.h`, `dwarf-regs.h`, and `arch/mips/include/uapi/asm/perf_regs.h`.

## Integration Points

`dwarf-regs.c` dispatches here for `EM_MIPS`, allowing generic perf DWARF consumers to handle MIPS sampled registers.

## Risks

Only PC differs from identity mapping. If other MIPS UAPI registers diverge from DWARF numbering, this helper would need a fuller table. The special PC handling happens before range validation, so it relies on `PERF_REG_MIPS_PC` being a legitimate enum value.

## Test and Build Signals

Tests should verify PC maps to 37, ordinary registers map to themselves, and negative or `PERF_REG_MIPS_MAX` inputs return `-ENOENT`.
