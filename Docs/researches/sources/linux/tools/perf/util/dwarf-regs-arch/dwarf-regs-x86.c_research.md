# Research: sources/linux/tools/perf/util/dwarf-regs-arch/dwarf-regs-x86.c

## Purpose

This file provides x86-specific register name parsing and perf-register-to-DWARF-register translation for both i386 and x86-64.

## Important APIs and Data Structures

- `struct dwarf_regs_idx` pairs accepted register spellings with DWARF register numbers.
- `i386_regidx_table[]` and `x86_64_regidx_table[]` accept full-width, partial-width, segment, SIMD, x87, flags, base, and instruction-pointer names.
- `__get_dwarf_regnum_i386()` and `__get_dwarf_regnum_x86_64()` parse user register strings.
- `__get_dwarf_regnum_for_perf_regnum_i386()` and `__get_dwarf_regnum_for_perf_regnum_x86_64()` map `PERF_REG_X86_*` enum values to DWARF numbers.

## Control Flow

Name parsing requires a leading `%`, strips that prefix, then linearly scans the architecture table. Perf-register mapping uses sparse arrays for i386 and x86-64, with explicit special handling for perf register 0 to avoid confusing valid DWARF 0 with the unsupported sentinel.

## Dependencies

It depends on `errno.h`, `string.h`, `linux/kernel.h`, `dwarf-regs.h`, and `arch/x86/include/uapi/asm/perf_regs.h`.

## Integration Points

`dwarf-regs.c` dispatches `EM_386` and `EM_X86_64` name and perf-register queries to these helpers. Perf probe register syntax and DWARF variable/register matching depend on the accepted name aliases and mapping tables.

## Risks

String tables are manually maintained and can contain alias mistakes; for example, register aliases must be checked carefully because wrong aliases silently map user input to the wrong DWARF register. Sparse-table boundary checks use `>` rather than `>=`, which is fragile. New x86 registers need updates in both name and perf mapping paths.

## Test and Build Signals

Tests should cover percent-prefixed register names, partial-register aliases, `%ip`/`%rip`/`%eip`, invalid names without `%`, i386 versus x86-64 differing mappings, and boundary perf register inputs.
