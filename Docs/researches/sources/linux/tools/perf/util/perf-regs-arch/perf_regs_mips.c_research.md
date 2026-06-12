# Research: sources/linux/tools/perf/util/perf-regs-arch/perf_regs_mips.c

## Purpose
`perf_regs_mips.c` maps MIPS perf register IDs to display names and exposes mask/IP/SP helpers.

## Important APIs/data structures
Exports are `__perf_reg_mask_mips`, `__perf_reg_name_mips`, `__perf_reg_ip_mips`, and `__perf_reg_sp_mips`. Names include `PC` and numbered general registers such as `$1`, `$2`, and `$31`.

## Control flow
The mask function returns `PERF_REGS_MASK`. Name lookup switches over supported register constants and returns null otherwise. IP maps to `PERF_REG_MIPS_PC`; SP maps to `PERF_REG_MIPS_R29`.

## Dependencies
It depends on generic perf register declarations and MIPS architecture perf register constants.

## Integration points
Generic perf register parsing/display paths use this file for MIPS samples and MIPS-target perf data.

## Risks
Only registers present in the switch have names; missing architecture aliases such as conventional ABI names are not exposed here. No runtime probing is performed.

## Test/build signals
Build on MIPS validates constants. Runtime tests should check all names, invalid IDs, mask, IP, and SP.
