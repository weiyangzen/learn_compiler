# Research: sources/linux/tools/perf/util/dwarf-regs-arch/dwarf-regs-riscv.c

## Purpose

This file implements RISC-V perf-register-to-DWARF-register translation.

## Important APIs and Data Structures

- `__get_dwarf_regnum_for_perf_regnum_riscv(int perf_regnum)` is the architecture hook.
- `PERF_REG_RISCV_MAX` defines the valid UAPI range.

## Control Flow

The helper returns `-ENOENT` for negative or out-of-range register numbers. Valid register numbers are returned unchanged.

## Dependencies

It includes `errno.h`, `dwarf-regs.h`, and `arch/riscv/include/uapi/asm/perf_regs.h`.

## Integration Points

The generic dispatcher in `dwarf-regs.c` calls this helper for `EM_RISCV`. The result is used by DWARF frame, variable, and annotation paths.

## Risks

Identity mapping assumes RISC-V perf register values match DWARF register numbers. Any future UAPI pseudo-registers or numbering divergence would need explicit translation.

## Test and Build Signals

Tests should cover representative valid registers, `-1`, and `PERF_REG_RISCV_MAX`. Build success confirms UAPI constants are available.
