# Research: sources/linux/tools/perf/util/perf-regs-arch/perf_regs_aarch64.c

## Purpose
`perf_regs_aarch64.c` implements AArch64 register naming, sample register mask selection, instruction pointer/stack pointer IDs, and SDT argument operand translation.

## Important APIs/data structures
Exports include `__perf_sdt_arg_parse_op_arm64`, `__perf_reg_mask_arm64`, `__perf_reg_name_arm64`, `__perf_reg_ip_arm64`, and `__perf_reg_sp_arm64`. Static regexes recognize `xN` operands and `[sp]`/`[sp, NUM]` stack operands. `SMPL_REG_MASK` builds optional register bits such as VG.

## Control flow
SDT parsing lazily compiles regexes, converts `xN` to `%xN`, converts stack memory operands to `+offset(%sp)`, and skips unsupported operands. Register mask selection returns the base mask for interrupt mode, and for user mode adds SVE VG when hardware capability and kernel perf support are present, probing with `perf_event_open`.

## Dependencies
It depends on AArch64 perf register constants, `getauxval(AT_HWCAP)`, regex, perf syscall wrappers, event attr initialization, and debug/zalloc helpers.

## Integration points
Generic perf register APIs call these architecture-specific symbols. SDT/probe code uses the operand parser to translate marker arguments into uprobe-compatible syntax.

## Risks
SVE VG availability depends on both hardware capability and kernel support. Regex-supported SDT syntax is intentionally limited; unsupported forms are skipped. The mask probe opens a hardware cycles event and may fail under permissions or PMU restrictions.

## Test/build signals
Tests should cover register name lookup, IP/SP IDs, SDT operands `x0`, `x31`, `[sp]`, `[sp, 16]`, unsupported operands, and SVE-capable/non-SVE systems.
