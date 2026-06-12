# Research: sources/linux/arch/arm/probes/uprobes/actions-arm.c

## Purpose
This file adapts generic ARM instruction decoding to uprobe execution-out-of-line (XOL) semantics. Its main job is to rewrite or emulate probed instructions that read or write `PC`, so single-stepped user instructions behave correctly after being relocated into the XOL slot.

## Important APIs/data structures
- `uprobes_substitute_pc(unsigned long *pinsn, u32 oregs)`: rewrites operands so `PC` uses a substitute register when necessary.
- `decode_pc_ro()`, `decode_wb_pc()`, `decode_ldr()`, `decode_rd12rn16rm0rs8_rwflags()`, `uprobe_decode_ldmstm()`: decoder callbacks used by the ARM probe decoder.
- `struct arch_uprobe`: carries rewritten instruction words in `ixol[]`, selected substitute register in `pcreg`, and `prehandler`/`posthandler`.
- `uprobes_probes_actions[]`: architecture action table mapping decode classes like `PROBES_LOAD`, `PROBES_BRANCH`, and `PROBES_LDMSTM` to handlers or decoders.

## Control flow
- `uprobes_substitute_pc()` scans decoded operand metadata, computes the set of free general registers, and either keeps real `PC`, picks a substitute register, or rejects the instruction if no safe register exists.
- `decode_pc_ro()` applies that substitution for instructions that only read `PC`; if substitution is needed it installs `uprobe_set_pc()` and `uprobe_unset_pc()` around XOL execution.
- `decode_wb_pc()` extends that flow for instructions that can write back to the destination register; if the destination is `PC`, it switches the posthandler to `uprobe_aluwrite_pc()` or `uprobe_write_pc()`.
- `uprobe_decode_ldmstm()` handles block transfers specially: it rejects base register `PC`, rejects impossible LR/PC conflicts, rewrites register lists to use `LR` instead of `PC`, and sets matching pre/post handlers.
- `uprobes_probes_actions[]` is consumed by `arm_probes_decode_insn()` in `core.c` to select these callbacks during probe analysis.

## Dependencies
- ARM decode headers `../decode.h` and `../decode-arm.h`.
- `core.h` for shared ARM uprobe interfaces.
- Register/PC helper functions such as `alu_write_pc()`, `load_write_pc()`, `simulate_blx1()`, `simulate_blx2bx()`, and `simulate_bbl()`.
- Generic kernel/uprobe types from `<linux/uprobes.h>` and `struct pt_regs`.

## Integration points
- Called from `arch_uprobe_analyze_insn()` via `arm_probes_decode_insn()` in `core.c`.
- Populates per-probe metadata later consumed by `arch_uprobe_pre_xol()` and `arch_uprobe_post_xol()`.
- Bridges generic ARM probe decoding with uprobe-specific XOL relocation constraints.

## Risks
- PC-relative ARM instructions are fragile under relocation; wrong substitution or wrong posthandler would corrupt control flow or register state.
- `LDM/STM` handling rejects several cases rather than emulate all of them, so instruction coverage is intentionally incomplete.
- The logic assumes ARM mode only; Thumb handling is absent in this backend.

## Test/build signals
- Builds as part of `actions-arm.o` when `CONFIG_UPROBES` is enabled.
- Runtime signals would be successful probing of ARM instructions that reference `PC`, especially loads/stores, ALU ops, and block transfers.
- Failures would likely surface as rejected probes, wrong return targets, or corrupted registers after single-step.
