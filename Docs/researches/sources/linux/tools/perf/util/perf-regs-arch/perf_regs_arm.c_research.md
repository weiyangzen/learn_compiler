# Research: sources/linux/tools/perf/util/perf-regs-arch/perf_regs_arm.c

## Purpose
`perf_regs_arm.c` provides ARM register mask, name, instruction pointer, and stack pointer mappings for the generic perf register abstraction.

## Important APIs/data structures
Exports are `__perf_reg_mask_arm`, `__perf_reg_name_arm`, `__perf_reg_ip_arm`, and `__perf_reg_sp_arm`. The name function maps ARM perf register IDs to strings such as `r0`, `fp`, `ip`, `sp`, `lr`, and `pc`.

## Control flow
The mask function returns `PERF_REGS_MASK` regardless of interrupt/user mode. Name lookup is a switch over architecture register constants, returning null for unknown IDs.

## Dependencies
It depends on the generic perf register header and ARM architecture perf register constants.

## Integration points
Used by register option parsing, sampled register display, and callchain/reporting code on ARM builds.

## Risks
The implementation has no runtime probing; it assumes the architecture mask is valid. Unknown or newer register IDs return null until the mapping is updated.

## Test/build signals
Build on ARM validates constants. Runtime tests should verify register mask, name table, and IP/SP mappings.
