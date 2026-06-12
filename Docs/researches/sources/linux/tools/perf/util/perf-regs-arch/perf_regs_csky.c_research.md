# Research: sources/linux/tools/perf/util/perf-regs-arch/perf_regs_csky.c

## Purpose
`perf_regs_csky.c` provides C-SKY register mask, name, instruction pointer, and stack pointer mappings for perf.

## Important APIs/data structures
Exports are `__perf_reg_mask_csky`, `__perf_reg_name_csky`, `__perf_reg_ip_csky`, and `__perf_reg_sp_csky`. The file defines fallback ELF ABI flags and forces V2 register definitions for access to the full constant set.

## Control flow
The mask function returns `PERF_REGS_MASK`. Name lookup rejects extended register IDs when ELF flags indicate ABI V2, then switches over normal, extended, TLS, HI, and LO register constants. IP maps to `PERF_REG_CSKY_PC`; SP maps to `PERF_REG_CSKY_SP`.

## Dependencies
It depends on ELF `e_flags`, C-SKY architecture perf register constants, and generic perf register declarations.

## Integration points
Generic register name/mask code calls this implementation when handling C-SKY samples or ELF objects.

## Risks
ABI-dependent extended register filtering is easy to invert when constants change. The forced `__CSKYABIV2__` define means this file intentionally selects one view of architecture headers.

## Test/build signals
Tests should check ABI flag behavior, standard/extended register names, null on invalid IDs, and IP/SP mappings.
