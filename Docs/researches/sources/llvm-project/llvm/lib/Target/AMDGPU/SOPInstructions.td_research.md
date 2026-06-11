# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/SOPInstructions.td

Source group: `group-006464-c62c69fb5bc9`
Grouped report: `Docs/researches/groups/group-006464-c62c69fb5bc9_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/SOPInstructions.td`
Purpose: TableGen source for AMDGPU scalar instruction families `SOP1`, `SOP2`, `SOPK`, `SOPC`, and `SOPP`. It defines pseudo-instruction classes, real encodings, SelectionDAG/GlobalISel-style patterns, subtarget gating, mnemonic aliases/renames, and per-GFX-generation opcode mappings.

Important symbols/configuration:
- Base abstractions: `SOP_Pseudo`, `SOP1_Pseudo`, `SOP2_Pseudo`, `SOPK_Pseudo`, `SOPC_Pseudo`, `SOPP_Pseudo` establish shared flags like `SALU`, scheduling (`SchedRW`), `UseNamedOperandTable`, `has_sdst`, and codegen-only pseudo behavior.
- Real encoding classes: `SOP1_Real`, `SOP2_Real32/64`, `SOPK_Real32/64`, `SOPC_Real`, `SOPP_Real_32/64` map operands into instruction bitfields (`Inst{...}`), so this file is directly ABI/binary-tooling relevant.
- Pattern helpers: `UniformUnaryFrag`, `UniformBinFrag`, `UniformTernaryFrag`, `DivergentBinFrag`, `UniformSelect`, `ScalarNot2Pat` constrain instruction selection to uniform/divergent cases and encode legalization preferences.
- Subtarget predicates are pervasive: `isGFX6...`, `isGFX9Plus`, `isGFX10Plus`, `isGFX11Plus`, `isGFX12Plus`, `isGFX1250Plus`, `HasSALUFloatInsts`, `HasVGPRIndexMode`, `HasSWakeupBarrier`, `HasWaitXcnt`, etc. The same logical opcode often has different availability, opcode numbers, or names by generation.
- Alias/rename machinery is substantial: many `defm` use renamed mnemonics for newer ISAs, e.g. `s_add_co_u32`, `s_min_num_f32`, `s_get_pc_i64`, `s_wait_alu`.

Dependencies:
- Inherits from AMDGPU backend TableGen classes like `InstSI`, `SIMCInstr`, `Enc32/64`, `SPseudoInstSI`, register classes (`SReg_*`, `SSrc_*`), and many target-specific predicates/intrinsics.
- Uses LLVM pattern operators and AMDGPU-specific intrinsics such as `int_amdgcn_*`, `readcyclecounter`, `get_fpmode`.

Integration role:
- Central instruction-description source consumed by TableGen for assembler/disassembler, instruction selection, scheduling metadata, operand naming, and encoding tables.
- Encodes both frontend-visible assembly syntax and backend lowering/selection decisions, so it bridges parser/printer, ISel, and MC layers.

Risks:
- Opcode/mnemonic drift across generations is easy to break because the same logical instruction is repeatedly redefined via `defm` families.
- Pseudos with side effects or custom inserters (`S_GETREG_B32`, barrier pseudos, `S_BARRIER_SIGNAL_ISFIRST_IMM`) carry semantic traps if reused naively in patterns.
- Uniform-vs-divergent pattern gating is correctness-sensitive; relaxing these fragments could select SALU ops for divergent values.
- Some comments note hardware anomalies or current limitations, e.g. `S_GETPC_B64_pseudo` workaround and `FIXME` notes about pattern emission or immediate truncation.

Study notes:
- Read top-down by family: first understand pseudo/real class layering, then one instruction family at a time.
- For ISA evolution, compare `defm` blocks per generation rather than per mnemonic; renames are a recurring theme.
- The pattern sections near the middle are the clearest view of which IR operations intentionally map to scalar ops.
- The bottom half is mostly encoding tables; treat it as the authoritative per-GFX opcode map.
