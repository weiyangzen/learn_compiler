# Research: sources/linux/tools/perf/util/dwarf-regs-arch/dwarf-regs-arm.c

## Purpose

This file maps ARM perf register numbers to DWARF register numbers for code paths that translate sampled register sets into debuginfo register identifiers.

## Important APIs and Data Structures

- `__get_dwarf_regnum_for_perf_regnum_arm(int perf_regnum)` is the single exported architecture helper.
- It uses `PERF_REG_ARM_MAX` from the ARM UAPI perf register header.

## Control Flow

The helper rejects negative values and values greater than or equal to `PERF_REG_ARM_MAX` with `-ENOENT`. Valid register numbers are returned unchanged, reflecting a one-to-one ARM perf-to-DWARF numbering contract.

## Dependencies

It depends on `<errno.h>`, `dwarf-regs.h`, and `arch/arm/include/uapi/asm/perf_regs.h`.

## Integration Points

`dwarf-regs.c` dispatches to this helper for `EM_ARM` in `get_dwarf_regnum_for_perf_regnum()`. DWARF-based stack, variable, and annotation code then uses the returned number with libdw.

## Risks

The implementation assumes ARM perf register numbering stays aligned with DWARF numbering. Any future UAPI register insertion or architecture-specific exception would require an explicit translation table instead of identity mapping.

## Test and Build Signals

Build success confirms the ARM UAPI constants are visible. Tests should check boundary values `-1`, `PERF_REG_ARM_MAX`, and representative valid registers, plus cross-architecture dispatch through `get_dwarf_regnum_for_perf_regnum()`.
