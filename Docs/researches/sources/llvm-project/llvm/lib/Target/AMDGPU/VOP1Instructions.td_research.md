# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/VOP1Instructions.td

Source group: `group-006466-931be8774998`
Grouped report: `Docs/researches/groups/group-006466-931be8774998_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/VOP1Instructions.td`
- Purpose: the main TableGen source for AMDGPU VOP1 unary vector instructions, covering pseudo definitions, operand profiles, ISel patterns, extensions (SDWA/DPP/DPP8), and per-generation real encodings from GFX6 through GFX13.
- Important symbols: base encodings `VOP1e`, `VOP1_SDWAe`, `VOP1_SDWA9Ae`; class stack `VOP1_Pseudo`, `VOP1_Real`, `VOP1Inst`, `VOP1Inst_t16_with_profiles`, and many generation-specific `VOP1_Real_*` multiclasses.
- Content scope: scalar/vector conversions, transcendental ops, bit ops, `readfirstlane`, movrel/permlane operations, BF16/FP8 conversion families, true16/fake16 variants, and wave-size-sensitive aliases.
- Integration role: this file is central to assembler/disassembler opcode tables, SelectionDAG lowering, scheduling metadata, and architectural feature gating via predicates like `isGFX11Plus`, `HasBF16ConversionInsts`, `UseRealTrue16Insts`, `HasPermlane16Swap`, and many others.
- ABI/tooling relevance: fixed opcode assignments are emitted per generation, and alias defs such as `AMDGPUMnemonicAlias` preserve source compatibility across renamed mnemonics.
- Risks: heavy duplication across generations and variants increases drift risk; many special cases are called out in comments, including fake16 op-sel differences, VGPR-indexing pseudos, and parser-only wave32/64 spellings for `vcc_lo` vs `vcc`.
- Study note: the fastest way to trace one instruction is pseudo/profile definition -> generic pattern/flags -> generation-specific `defm` real encodings near the bottom.
