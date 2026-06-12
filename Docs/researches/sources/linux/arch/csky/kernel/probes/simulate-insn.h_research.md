# Research: sources/linux/arch/csky/kernel/probes/simulate-insn.h

## Purpose
This header defines the Hexagon-facing interface surface for `sources/linux/arch/csky/kernel/probes/simulate-insn.h`. It packages inline helpers, constants, and type contracts that other architecture or generic kernel code includes to access the behavior represented by `__CSKY_KERNEL_PROBES_SIMULATE_INSN_H`, `__CSKY_INSN_FUNCS`, and `CSKY_INSN_SET_SIMULATE`.

## Important APIs/Data Structures
Primary callable surface: `__CSKY_INSN_FUNCS`. Important types or declarations: `struct pt_regs`. Important constants/macros: `__CSKY_KERNEL_PROBES_SIMULATE_INSN_H`, `__CSKY_INSN_FUNCS`, and `CSKY_INSN_SET_SIMULATE`.

## Control Flow
There is little standalone runtime flow in the header itself. Instead, call sites in including translation units expand the inline helpers or macros here, so the effective flow is determined by how those units use the exported operations and constants.

## Dependencies
Dependencies are mostly implicit in the architecture subtree and the generic Linux interfaces this artifact targets.

## Integration Points
This header is an integration seam: architecture `.c` files and generic kernel code include it to obtain Hexagon-specific implementations or constants. The real integration point is therefore every translation unit that depends on the declarations exported here.

## Risks
Inline assembly, macros, or type definitions in headers can create wide fan-out regressions because many translation units compile them independently. Constant or macro contract changes around `__CSKY_KERNEL_PROBES_SIMULATE_INSN_H`, `__CSKY_INSN_FUNCS`, and `CSKY_INSN_SET_SIMULATE` may silently break callers.

## Test/Build Signals
Build health is signaled first by successful architecture compilation with the relevant config options enabled.
