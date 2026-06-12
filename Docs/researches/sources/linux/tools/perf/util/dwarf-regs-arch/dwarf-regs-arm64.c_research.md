# Research: sources/linux/tools/perf/util/dwarf-regs-arch/dwarf-regs-arm64.c

## Purpose

This file provides the AArch64 perf-register-to-DWARF-register translation helper used by perf's generic DWARF register dispatch.

## Important APIs and Data Structures

- `__get_dwarf_regnum_for_perf_regnum_arm64(int perf_regnum)` is the architecture hook.
- `PERF_REG_ARM64_MAX` defines the valid perf register range.

## Control Flow

The function validates that the input is in `[0, PERF_REG_ARM64_MAX)` and returns `-ENOENT` otherwise. Valid values are returned unchanged, so the mapping is identity.

## Dependencies

It includes `errno.h`, `dwarf-regs.h`, and `arch/arm64/include/uapi/asm/perf_regs.h`.

## Integration Points

`dwarf-regs.c` calls this helper for `EM_AARCH64`. The result feeds libdw frame/register consumers and perf annotation or probe features that relate sampled registers to DWARF variables.

## Risks

Identity mapping is correct only while the ARM64 UAPI register enum mirrors DWARF numbering. Special pseudo-registers or future layout changes would be silently misrepresented unless this helper gains a table.

## Test and Build Signals

Build validates header availability. Runtime/unit checks should cover lower and upper bounds and compare known ARM64 register samples against expected DWARF numbers.
