# Research: sources/linux/tools/perf/util/perf-regs-arch/perf_regs_s390.c

## Purpose
`perf_regs_s390.c` implements s390 register mask/name mappings, IP/SP helpers, and SDT operand validation/translation.

## Important APIs/data structures
Exports are `__perf_reg_mask_s390`, `__perf_reg_name_s390`, `__perf_reg_ip_s390`, `__perf_reg_sp_s390`, and `__perf_sdt_arg_parse_op_s390`. Register names include `R0`-`R15`, `FP0`-`FP15`, `MASK`, and `PC`. Static regexes accept `%rN` and signed displacement forms.

## Control flow
The mask function returns `PERF_REGS_MASK`. Name lookup is a switch over architecture constants. SDT parsing lazily compiles regexes, accepts either a register or displacement expression, copies the matched operand into a newly allocated output string, and skips unsupported operands.

## Dependencies
It depends on regex, s390 perf register constants, debug logging, zalloc, and Linux kernel helpers.

## Integration points
Generic register display/selection uses this implementation for s390. SDT argument handling uses the parser to determine what can be represented in uprobe syntax.

## Risks
The regex initialization state has multiple values and must stay consistent on partial compile failure. SDT translation is conservative and may skip valid assembler forms not matched by the two regexes.

## Test/build signals
Tests should cover register names, IP/SP mapping, SDT `%r1`, `48(%r1)`, signed displacements, unsupported operands, and regex initialization failure behavior where injectable.
