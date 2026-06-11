# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/VOP2Instructions.td

Source group: `group-006466-931be8774998`
Grouped report: `Docs/researches/groups/group-006466-931be8774998_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/VOP2Instructions.td`
- Purpose: defines the AMDGPU VOP2 two-source instruction family, including normal arithmetic, carry-producing forms, MADK/MAC/FMAC, dot-product accumulators, lane ops, packed conversions, 16-bit variants, and all real encodings across generations.
- Important symbols: encoding classes `VOP2e`, `VOP2_MADKe`, `VOP2_MADK64e`, `VOP2_SDWAe`, `VOP2_SDWA9Ae`; pseudo/real scaffolding `VOP2_Pseudo`, `VOP2_Real`, `VOP2Inst`, `VOP2bInst`, `VOP2eInst`, and their true16/fake16 variants.
- Profile layer: special profiles model carry-in/out and SGPR/VCC interactions (`VOP2b_I32_I1_I32_I32*`), MAC/FMAC source tying (`VOP_MAC*`), lane ops (`VOP_READLANE`, `VOP_WRITELANE`), and special 16-bit/ldexp behavior.
- ISel integration: many helper patterns map divergent DAG ops, i64 ops split into 32-bit halves, saturating add/sub via clamp bits, LDEXP_F16 special lowering, and dot-product intrinsics to concrete VOP2/VOP3 forms.
- Real encoding coverage: separate multiclass families handle GFX11-13, GFX10, GFX6/7, VI/GFX8/9, and GFX90A, including parser aliases for renamed carry mnemonics and wave-size-specific `vcc` spellings.
- Integration role: this is a core backend spec for binary encoding, asm parsing/printing, instruction selection, scheduling flags, and feature gating for nearly all two-operand VALU math.
- Risks: complexity is especially high because the same logical op may exist as VOP2, VOP3, SDWA, DPP, DPP8, MADK, or generation-specific renamed aliases; opcode conflicts are handled by decoder namespaces and predicates, so misreading the active path is easy.
- Study note: for any mnemonic, follow the chain `VOPProfile` -> pseudo `defm` -> pattern helpers -> per-generation real `defm`; carry forms (`V_ADD_*`, `V_SUB_*`, `V_ADDC_*`, `V_SUBB_*`) are a good example of how naming and encoding diverge by architecture.
