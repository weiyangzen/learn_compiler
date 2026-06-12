# Research: sources/linux/arch/arm/probes/decode-arm.c

## Purpose
This file implements ARM-mode instruction decoding for the ARM probe framework. It classifies instructions into supported, simulated, emulated, or rejected forms and exposes the master decode table used to prepare kprobe/uprobe instruction handling.

## Important APIs/data structures
- Simulation helpers:
  - `simulate_bbl`
  - `simulate_blx1`
  - `simulate_blx2bx`
  - `simulate_mrs`
  - `simulate_mov_ipsp`
- Decode tables are encoded as `const union decode_item [...]` arrays, ending in the exported `probes_decode_arm_table[]`.
- Public decode entry point:
  - `arm_probes_decode_insn(probes_opcode_t insn, struct arch_probes_insn *asi, bool emulate, const union decode_action *actions, const struct decode_checker *checkers[])`
- `arm_singlestep` is the per-instruction stepping wrapper that advances `PC` before invoking the chosen handler.

## Control flow
- The file is dominated by static decode tables. Control flow is table-driven rather than switch-based:
  1. top-level `probes_decode_arm_table` partitions the opcode space by major ARM instruction classes
  2. nested tables refine that classification with masks and expected bit patterns
  3. each match emits one of several decode actions: simulate, emulate, reject, custom, or table descent
  4. `arm_probes_decode_insn` sets up single-step and condition-check hooks, then delegates to the shared decoder engine via `probes_decode_insn`
- The simulation helpers implement a small subset of instructions directly in C, mainly branch and CPSR-read behavior.
- Rejected classes cluster around instructions that are hard or unsafe to probe, such as mode-changing, coprocessor, or specially stateful operations.

## Dependencies
- Depends on the shared probe decode framework from `decode.h`.
- Uses declarations from `decode-arm.h`.
- Uses ARM register layout from `struct pt_regs` and PSR bit definitions.
- Exports `probes_decode_arm_table` under the ARM kprobes test-module configuration.

## Integration points
- `decode-arm.h` declares the simulation helpers and the public decode entry point implemented here.
- The file plugs into a generic decode engine through `probes_decode_insn`, supplying ARM-specific tables and condition-code checks.
- The exported top-level table is an integration point for decoder tests and any code that wants direct access to the ARM decode map.
- Build integration is controlled by `arch/arm/probes/Makefile`, which includes this file for uprobes and some kprobe configurations.

## Risks
- Table order is semantically significant; the file explicitly warns against rearranging tests because masks rely on earlier classification steps.
- Instruction coverage is partial by design: unsupported instructions are rejected, so extending support requires careful placement in the decode hierarchy.
- Decode correctness depends on subtle register constraints embedded through macros like `REGS(...)`; a wrong constraint can admit unsafe probepoints.
- Simulation helpers must exactly reproduce architectural side effects for the limited instructions they handle.

## Test/build signals
- Successful compilation depends on the shared decode macros and action/checker definitions matching the table encodings here.
- Strong runtime tests should include:
  - classification of representative instructions from each top-level table
  - branch/BL/BLX simulation correctness
  - rejection of forbidden instructions
  - condition-code handling through `asi->insn_check_cc`
- The optional `EXPORT_SYMBOL_GPL(probes_decode_arm_table)` under test-module configuration is a signal that direct table-based testing is expected.
