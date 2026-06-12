# Research: sources/linux/arch/csky/kernel/probes/simulate-insn.c

## Purpose
This implementation file provides the simulate-insn.c architecture-specific runtime logic for sources/linux/arch/csky/kernel/probes. The visible entry points center on `csky_insn_reg_get_val`, `csky_insn_reg_set_val`, `simulate_br16`, `simulate_br32`, and `simulate_bt16` and the file uses local macros such as architecture encodings to translate Linux core hooks into target-specific behavior.

## Important APIs/Data Structures
Primary callable surface: `csky_insn_reg_get_val`, `csky_insn_reg_set_val`, `simulate_br16`, `simulate_br32`, `simulate_bt16`, `simulate_bt32`, `simulate_bf16`, `simulate_bf32`, `simulate_jmp16`, and `simulate_jmp32`. Important types or declarations: `struct pt_regs`. Direct dependencies exposed in the file include `linux/bitops.h`, `linux/kernel.h`, `linux/kprobes.h`, `decode-insn.h`, and `simulate-insn.h`.

## Control Flow
Control flow is organized around helper-to-entry-point progression: file-local logic prepares architecture state, then externally reachable routines such as `csky_insn_reg_get_val`, `csky_insn_reg_set_val`, `simulate_br16`, `simulate_br32`, and `simulate_bt16` validate inputs, invoke lower-level kernel primitives, and finish by updating CPU, tracing, or MM-visible state.

## Dependencies
Header-level dependencies: `linux/bitops.h`, `linux/kernel.h`, `linux/kprobes.h`, `decode-insn.h`, and `simulate-insn.h`.

## Integration Points
`sources/linux/arch/csky/kernel/probes/simulate-insn.c` integrates upward with generic kernel subsystems through exported routines such as `csky_insn_reg_get_val`, `csky_insn_reg_set_val`, `simulate_br16`, `simulate_br32`, `simulate_bt16`, and `simulate_bt32` and downward with architecture support from `linux/bitops.h`, `linux/kernel.h`, `linux/kprobes.h`, `decode-insn.h`, and `simulate-insn.h`. It is typically selected when the `sources/linux/arch/csky/kernel/probes` subtree is enabled.

## Risks
Architecture code is sensitive to ABI, register, cache, and memory-ordering assumptions; small logic changes can fail only on real hardware or SMP paths.

## Test/Build Signals
Build health is signaled first by successful architecture compilation with the relevant config options enabled.
