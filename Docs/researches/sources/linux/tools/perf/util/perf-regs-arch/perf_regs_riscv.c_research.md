# Research: sources/linux/tools/perf/util/perf-regs-arch/perf_regs_riscv.c

## Purpose
`perf_regs_riscv.c` provides RISC-V register mask, display-name, instruction pointer, and stack pointer mappings.

## Important APIs/data structures
Exports are `__perf_reg_mask_riscv`, `__perf_reg_name_riscv`, `__perf_reg_ip_riscv`, and `__perf_reg_sp_riscv`. Names follow the RISC-V ABI, including `pc`, `ra`, `sp`, `gp`, `tp`, temporaries, saved registers, and argument registers.

## Control flow
The mask function returns `PERF_REGS_MASK`. Name lookup switches over RISC-V perf register constants and returns null for unknown IDs. IP maps to `PERF_REG_RISCV_PC`; SP maps to `PERF_REG_RISCV_SP`.

## Dependencies
It depends on generic perf register declarations and RISC-V architecture register constants.

## Integration points
Used by perf register option parsing and sampled register display on RISC-V.

## Risks
The implementation assumes the static mask is sufficient and does not probe kernel support. Any future vector or extended register support would need additional mask/name handling.

## Test/build signals
Build on RISC-V validates constants. Runtime tests should verify the ABI name table, invalid IDs, mask, and IP/SP mapping.
