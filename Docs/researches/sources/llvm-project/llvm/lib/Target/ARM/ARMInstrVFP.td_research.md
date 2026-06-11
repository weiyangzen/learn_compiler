# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMInstrVFP.td

Source group: `group-006481-b86f04d057a8`
Grouped report: `Docs/researches/groups/group-006481-b86f04d057a8_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMInstrVFP.td`

Purpose: TableGen source for ARM VFP/FP16/BF16 instruction definitions, selection patterns, operand encodings, aliases, and system-register transfers. It is the declarative core that maps ARM floating-point IR/DAG patterns onto concrete ARM/VFP encodings and assembler syntax.

- Important symbols/configuration: custom `SDTypeProfile`/`SDNode` defs for compare and register-transfer nodes (`arm_cmpfp*`, `arm_fmstat`, `arm_fmdrr`, `arm_fmrrd`, `arm_vmov*`); immediate operand classes (`vfp_f16imm`, `vfp_f32imm`, `vfp_f64imm`) with `ARM_AM::*Imm` encoders; alignment-sensitive `PatFrag`s (`alignedload16/32`, `alignedstore16/32`); fixed-point `fbits16/fbits32` asm operands; extensive `Requires<[...]>` gating on subtarget features like `HasVFP2`, `HasFullFP16`, `HasBF16`, `HasV8_1MMainline`, `Has8MSecExt`.
- Dependencies: relies on ARM TableGen base classes/macros (`ADI5`, `ASbI`, `VFPAI`, `AXSI4FR`, etc.), target predicates/register classes (`SPR`, `DPR`, `HPR`, `MQPR`, `FPSCR_*`, `VPR`), SelectionDAG operators (`any_fadd`, `any_fma`, `ARMcmov`, `COPY_TO_REGCLASS`), and `ARM_AM` helper encoders. GlobalISel hooks appear via `GICustomOperandRenderer` and `GISelPredicateCode` for FP immediates.
- Integration role: feeds generated matcher/assembler/disassembler/scheduler data for ARM floating-point codegen. It also defines the encodings consumed by GlobalISel and SelectionDAG, and exposes system-register moves (`VMRS`, `VMSR`, `VLDR/VSTR` system regs) that higher layers legalize/select into.
- Risks: behavior is highly predicate-driven; small feature-guard mistakes can silently enable illegal encodings. Many instructions are marked `isUnpredicable`, have custom operand encodings, or intentionally blank patterns “for disassembly only”, so selection/MC support can diverge. FP16/BF16 paths mix `HPR`, `SPR`, `COPY_TO_REGCLASS`, and subregister inserts, which is easy to misread.
- Study notes: read by clusters: loads/stores, compare/status, register transfers, conversions, MAC/FMA, system-register ops, aliases. Track recurring flags like `Uses = [FPSCR_RM]`, `Defs = [FPSCR_NZCV]`, and `D = VFPNeon(A8)Domain`; they explain exception/rounding semantics and scheduling/pipeline sharing.
