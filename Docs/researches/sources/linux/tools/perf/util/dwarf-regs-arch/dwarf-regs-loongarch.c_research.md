# Research: sources/linux/tools/perf/util/dwarf-regs-arch/dwarf-regs-loongarch.c

## Purpose

This file supplies LoongArch perf-register-to-DWARF-register translation.

## Important APIs and Data Structures

- `__get_dwarf_regnum_for_perf_regnum_loongarch(int perf_regnum)` is the exported helper.
- `PERF_REG_LOONGARCH_MAX` bounds valid UAPI register numbers.

## Control Flow

The helper rejects negative and out-of-range values with `-ENOENT`. Valid inputs are returned unchanged, so LoongArch currently uses identity mapping from perf registers to DWARF registers.

## Dependencies

It includes `errno.h`, `dwarf-regs.h`, and `arch/loongarch/include/uapi/asm/perf_regs.h`.

## Integration Points

`dwarf-regs.c` dispatches to this helper for `EM_LOONGARCH`. Generic perf debuginfo and register consumers use the resulting DWARF register numbers.

## Risks

The implementation assumes UAPI and DWARF numbering stay aligned. Future pseudo-registers or non-DWARF perf register positions would require a table.

## Test and Build Signals

Build success validates LoongArch perf register constants. Tests should check valid identity mapping and invalid negative/upper-bound inputs.
