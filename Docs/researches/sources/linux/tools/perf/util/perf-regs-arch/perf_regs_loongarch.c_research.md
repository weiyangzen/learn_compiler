# Research: sources/linux/tools/perf/util/perf-regs-arch/perf_regs_loongarch.c

## Purpose
`perf_regs_loongarch.c` maps LoongArch perf register IDs to names and exposes mask/IP/SP helpers.

## Important APIs/data structures
Exports are `__perf_reg_mask_loongarch`, `__perf_reg_name_loongarch`, `__perf_reg_ip_loongarch`, and `__perf_reg_sp_loongarch`. The name table maps `PC` and `%r1` through `%r31`.

## Control flow
The mask function returns `PERF_REGS_MASK`. Name lookup uses a switch and returns null for unknown IDs. IP maps to `PERF_REG_LOONGARCH_PC`; SP maps to register 3.

## Dependencies
It depends on generic perf registers and LoongArch architecture register constants.

## Integration points
Used by generic register selection/display paths on LoongArch builds or when decoding LoongArch perf data.

## Risks
The stack pointer mapping is architecture-convention dependent. Any future register additions require updating the switch and mask constants.

## Test/build signals
Build on LoongArch validates constants. Runtime tests should verify mask, all names, invalid IDs, and IP/SP mapping.
