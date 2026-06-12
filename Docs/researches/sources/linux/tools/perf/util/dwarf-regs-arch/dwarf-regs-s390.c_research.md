# Research: sources/linux/tools/perf/util/dwarf-regs-arch/dwarf-regs-s390.c

## Purpose

This file maps s390 perf register identifiers to DWARF register numbers, including the architecture's non-linear floating-point register numbering.

## Important APIs and Data Structures

- `__get_dwarf_regnum_for_perf_regnum_s390(int perf_regnum)` is the exported helper.
- A sparse `dwarf_s390_regnums[]` table maps `PERF_REG_S390_*` values to DWARF GPR, FPR, mask, and PC numbers.

## Control Flow

The helper special-cases perf register 0 so it can validly return DWARF 0 despite zero being used as the sparse-table sentinel. Other inputs are range checked and table looked up; missing entries or invalid values return `-ENOENT`.

## Dependencies

It depends on `errno.h`, `dwarf-regs.h`, and `arch/s390/include/uapi/asm/perf_regs.h`.

## Integration Points

`dwarf-regs.c` calls this helper for `EM_S390`. The mapped values are used by libdw-backed register and variable consumers.

## Risks

Floating-point registers map in a non-sequential pattern, so accidental identity assumptions elsewhere would be wrong. The boundary check uses `>` instead of `>=`, making an input equal to `ARRAY_SIZE` fragile. Sparse-table zero sentinels require the explicit register-0 special case.

## Test and Build Signals

Tests should verify GPR identity mappings, FPR remapping order, mask/PC mappings, unsupported holes, and boundary handling. Build requires the s390 UAPI perf register header.
