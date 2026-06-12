# Research: sources/linux/tools/perf/util/perf-regs-arch/perf_regs_x86.c

## Purpose
`perf_regs_x86.c` implements x86 register mask probing, register-name mapping, IP/SP helpers, and SDT operand conversion from assembler register syntax to uprobe-compatible syntax.

## Important APIs/data structures
Exports include `__perf_sdt_arg_parse_op_x86`, `__perf_reg_mask_x86`, `__perf_reg_name_x86`, `__perf_reg_ip_x86`, and `__perf_reg_sp_x86`. `struct sdt_name_reg` and `sdt_reg_tbl` map many x86 register spellings (`%rax`, `%eax`, `%al`, etc.) to uprobe names (`%ax`, etc.). `SDT_OP_REGEX` matches optional signed displacement plus one register.

## Control flow
SDT parsing rejects scaled/indexed operands and constants, matches supported operands, creates a displacement prefix when parentheses imply memory addressing, renames the register, and formats the new operand. Interrupt register mask probing attempts to open a precise cycles event with `PERF_REG_EXTENDED_MASK`; on hybrid PMU systems it encodes the first core PMU type into config. Success returns base plus extended masks; failure returns the base mask. Name lookup maps general, segment, flags, and XMM registers.

## Dependencies
It depends on regex, x86 perf register constants, PMU discovery for hybrid systems, perf syscall wrappers, event attr initialization, debug/zalloc helpers, and Linux kernel helpers.

## Integration points
Generic register APIs use this for x86 sampled register masks and display. SDT/probe logic uses operand conversion for marker arguments before writing uprobe events.

## Risks
The SDT regex intentionally rejects common forms such as scaled addressing, RIP-relative symbols, and constants. Extended register probing can fail because of permissions or PMU constraints, reducing available interrupt registers. XMM naming groups adjacent register IDs under the same textual name.

## Test/build signals
Tests should cover SDT register aliases, memory operands with and without displacement, rejected scaled/constant operands, hybrid PMU extended mask probing, register name lookup including XMM entries, and IP/SP mappings.
