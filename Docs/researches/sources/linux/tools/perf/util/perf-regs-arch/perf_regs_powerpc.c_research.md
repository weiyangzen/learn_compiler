# Research: sources/linux/tools/perf/util/perf-regs-arch/perf_regs_powerpc.c

## Purpose
`perf_regs_powerpc.c` implements PowerPC register naming, optional extended interrupt register mask probing, IP/SP mappings, and SDT operand translation.

## Important APIs/data structures
Exports include `__perf_sdt_arg_parse_op_powerpc`, `__perf_reg_mask_powerpc`, `__perf_reg_name_powerpc`, `__perf_reg_ip_powerpc`, and `__perf_reg_sp_powerpc`. Static regexes support register and displacement forms. PVR constants identify POWER9, POWER10, and POWER11 for extended PMU register masks.

## Control flow
SDT parsing skips constant `i...` operands, lazily compiles regexes, converts register operands to `%gprN`, and converts displacement operands to signed `NUM(%gprN)` form. On native PowerPC builds, interrupt mask selection reads PVR, chooses an extended PMU mask for supported processors, probes kernel support with `perf_event_open`, and ORs it with `PERF_REGS_MASK` on success. Non-native or user-mode paths return the base mask.

## Dependencies
It depends on regex, PowerPC perf register constants, PowerPC PVR utilities, perf syscall wrappers, event attr initialization, debug/zalloc helpers, and kernel register constants.

## Integration points
Generic register APIs use these symbols for PowerPC sampled register handling. SDT/probe code uses the operand parser for marker arguments.

## Risks
The extended mask path is gated by build macros and runtime CPU model. Permission failures or unsupported kernel PMU behavior fall back silently to the base mask. SDT syntax support is limited to GPR/displacement forms; constants and complex operands are skipped.

## Test/build signals
Tests should cover SDT operand variants, unsupported constants, register name lookup, IP/SP mappings, native POWER9/10/11 extended mask probing, and non-native fallback builds.
