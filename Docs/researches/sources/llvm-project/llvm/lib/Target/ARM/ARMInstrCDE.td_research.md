# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMInstrCDE.td

Source group: `group-006478-364524b5365c`
Grouped report: `Docs/researches/groups/group-006478-364524b5365c_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMInstrCDE.td`
- Purpose: TableGen description of ARM CDE (Custom Datapath Extension) instructions, including integer `CX*` and FP/vector `VCX*` forms plus intrinsic-selection patterns.
- Important symbols/configuration: width-parametric immediates (`BitWidthImmOperand`, `BitWidthImm` and `imm_3b`..`imm_13b`), base classes `CDE_Instr`, `CDE_GPR_Instr`, `CDE_FP_Vec_Instr`, `CDE_FP_Instr`, `CDE_Vec_Instr`, parameter carriers `CX_Params` / `VCX_Params`, and register operand templates for single/dual GPR, SPR/DPR, and MQPR forms.
- Dependencies visible here: `Thumb2XI` instruction format support, ARM register classes and predicates such as `HasCDE`, `HasFPRegs`, `HasMVEInt`, `HasMVEFloat`, plus `vpred_ops` predication machinery defined in the shared format layer.
- Integration role: this file generates encoding/asm/decoder metadata and the `Pat` mappings from `int_arm_cde_*` intrinsics to concrete instructions, including predicated MVE vector forms with inactive-lane handling.
- Risks: encoding is bit-sensitive and heavily templated; `acc` variants rely on tied operand constraints like `"$Rd = $Rd_src"` / `"$Qd = $Qd_src"`, so mistakes affect register allocation or semantic correctness. The `Unpredictable` masks on vector encodings also matter for decoder behavior.
- Study notes: read it in layers: immediate classes, common CDE base, `CX1/2/3` scalar GPR forms, then `VCX1/2/3` FP and MVE vector variants, then the intrinsic patterns at the bottom.
