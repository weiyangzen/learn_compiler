# Research: sources/llvm-project/llvm/lib/Target/AArch64/SMEInstrFormats.td

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Target/AArch64/SMEInstrFormats.td`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AArch64/SMEInstrFormats.td/chunk-f82f5c697c43-00001-of-00002_research.md` |
| 2 | 262144-294796 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AArch64/SMEInstrFormats.td/chunk-f82f5c697c43-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-f82f5c697c43-00001-of-00002`

## `sources/llvm-project/llvm/lib/Target/AArch64/SMEInstrFormats.td`

**Purpose:** TableGen format library for AArch64 SME/SME2/SME2.1 instruction definitions. This chunk defines reusable instruction classes, multiclasses, pseudos, aliases, SelectionDAG patterns, and encoding layouts for SME matrix tile operations, ZA/ZA array moves, loads/stores, outer products, multi-vector operations, lookup-table (`ZT`) operations, and related SVE2 helpers.

**Important symbols/configuration:**
- Complex patterns: `imm_to_tile*`, `imm_to_zt`, `tileslice*`, `tileslicerange*`, `am_sme_indexed_b4`.
- Pseudo mapping: `getSMEPseudoMap`, `SMEPseudo2Instr`, plus many `*_PSEUDO` definitions used to map intrinsic-friendly operands to real encodings.
- Custom-lowered SDNodes: `AArch64SMELdr`, `AArch64SMEStr` using `AArch64ISD::SME_ZA_LDR/STR`.
- SME state control: `MSRpstatesvcrImm1` and aliases `smstart`, `smstop`, `smstart sm/za`, `smstop sm/za`.
- Major instruction families visible here:
  - Outer products: `sme_fp_outer_product_inst`, `sme_int_outer_product_inst`, widening/quarter/sparse variants.
  - ZA tile loads/stores: `sme_mem_ld_ss*`, `sme_mem_st_ss*`.
  - Spill/fill: `sme_spill*`, `sme_fill*`.
  - Tile/vector moves: `sme_vector_to_tile*`, `sme_tile_to_vector*`, SME2 `mova`/`movaz` variants.
  - Zeroing: `sme_zero`, `sme2_zero_zt`, `sme2p1_zero_matrix`.
  - SME2 multi-vector arithmetic, conversion, clamp, zip, select, saturating shifts.
  - SME2 lookup table instructions: `sme2_luti*`, `sme2_lut_single`, `sme2_luti6_*`.
- Encoding is expressed directly with `let Inst{...}` bit assignments, often parameterized by element size, vector group size (`vgx2`/`vgx4`), tile orientation, and operand type.

**Dependencies:**
- Relies on AArch64 TableGen infrastructure: `I`, `Pseudo`, `Sched`, `InstAlias`, `Pat`, `ComplexPattern`, `SDNode`, `SDTypeProfile`, register operands, matrix operands, predicate operands, and immediate operand classes defined elsewhere.
- Uses many target-specific operands/register classes visible by name only, such as `ZPR*`, `ZZ_*`, `ZZZZ_*`, `PPR*`, `PNRAny_p8to15`, `MatrixOp*`, `TileOp*`, `TileVectorOp*`, `ZTR`, `ZK`, `FPMR`, `FPCR`.
- Intrinsic pattern dependencies include numerous `int_aarch64_sme_*` operators and SVE pattern helpers like `SVE_1_Op_Passthru_Pat`, `SVE_3_Op_Pat`, `SVE2p1_Cvt_VG2_Pat`.
- Several pseudos explicitly depend on custom inserter handling in `AArch64ISelLowering.cpp` per comments.

**Integration role:**
- Acts as a reusable format layer consumed by concrete SME instruction definition files. Multiclasses here are intended to be instantiated elsewhere with specific mnemonics, op bits, operand types, and intrinsic operators.
- Bridges frontend LLVM intrinsics to machine instructions through `Pat` rules and pseudo instructions.
- Supplies assembler/disassembler surface through instruction format strings and `InstAlias` forms, including preferred spellings like `mov`, `mova`, and bracket elision aliases.
- Communicates memory and register effects to later compiler phases via `mayLoad`, `mayStore`, `hasSideEffects`, `Uses`, `Constraints`, `SMEMatrixType`, and `usesCustomInserter`.

**Risks:**
- Encoding definitions are dense and bit-precise; small `Inst{}` mistakes can silently create incorrect assembler, disassembler, or codegen behavior.
- Many pseudo-to-real mappings depend on name concatenation with `NAME`, `NAME # _PSEUDO`, and `!cast<Instruction>`; inconsistent naming will break pattern generation.
- Memory side-effect flags vary by pseudo and instruction. Incorrect `mayLoad`, `mayStore`, or `hasSideEffects` can cause invalid scheduling or optimization around ZA/SME state.
- Several classes use overlapping encodings or aliases with preference values; alias ambiguity is a likely maintenance hazard.
- Custom inserter comments mean TableGen alone is not enough to understand final semantics. Behavior depends on lowering code not included in this chunk.
- The chunk ends mid-file after `// SME2 lookup table two source regist`, so any later definitions or instantiations are unavailable.

**Study notes:**
- Start by separating real instruction encodings from pseudos. Real instructions inherit `I`; pseudos inherit `Pseudo` and usually set `usesCustomInserter`.
- Track the matrix target through `SMEMatrixType`: tile vs array and element width affect implicit ZA handling.
- For intrinsic lowering, follow the chain: intrinsic pattern -> pseudo -> custom inserter -> real instruction selected through `SMEPseudo2Instr`.
- For load/store and move families, element width controls both operand class and packed tile/immediate encoding bits.
- Pay close attention to `vgx2` vs `vgx4`: register operand classes and encoded register field widths differ throughout.
- FP8-related definitions often use `FPMR` and `FPCR`, making them distinct from otherwise similar integer/floating forms.

### Chunk 2: `chunk-f82f5c697c43-00002-of-00002`

## `sources/llvm-project/llvm/lib/Target/AArch64/SMEInstrFormats.td`

This chunk defines TableGen instruction formats and multiclass generators for AArch64 SME2/SME FP vector and ZA tile operations. It is backend description code: each class maps operands and mnemonic syntax onto fixed instruction bitfields, while multiclasses stamp out related instruction families, pseudo-instructions, aliases, and SelectionDAG patterns.

Important symbols include lookup-table vector formats `sme2_luti4_vector_vg4` and `_strided`, BF16/FP16/FP32/FP64/FP8 quarter-tile outer product classes, multi-vector multiply formats, and FP8 `fdot`/`fdotv` ZA-array formats. The tile outer-product classes consistently model destructive ZA accumulation with input/output tied through `let Constraints = "$ZAda = $_ZAda"` and most floating-point forms declare `let Uses = [FPCR]`; FP8 forms additionally use `FPMR`.

The multiclasses are the main integration layer. They generate concrete instruction variants such as single/single, multi/single, single/multi, and multi/multi vector forms, then pair real encodings with `_PSEUDO` definitions using `SMEPseudo2Instr`. They also attach lowering patterns like `SME2_ZA_Tile_Vec_*_Pat` and `SME2_ZA_TwoOp_*_Pat`, connecting target intrinsics or SDPatternOperators to real AArch64 SME2 instructions.

Key dependencies visible in this chunk are TableGen base classes and operand types from surrounding AArch64 backend definitions: `I`, `Sched`, `TileOp16/32/64`, `MatrixOp16/32`, `ZZ_*`, `ZZZZ_*`, `ZPR*`, `SMEMatrixTile*`, `SMEMatrixArray`, `VectorIndex*`, `sme_elm_idx0_7`, and pattern helpers. The chunk also depends on `InstAlias` and TableGen metaprogramming features such as `NAME`, token concatenation, `!cast<Instruction>`, and `!cast<SDPatternOperator>`.

Encoding risk is high because many classes differ only by small fixed bit patterns, operand widths, or operand register classes. Examples include `M`/`N` selecting single vs multi vector source forms, `S` changing signedness or related operation mode, and destination tile width changing the number of encoded `ZAda` bits. A wrong operand class or immediate range such as `timm32_0_1`, `timm32_0_3`, or `timm32_0_7` would likely produce assembler/disassembler or instruction-selection mismatches.

One notable study point: FP8 instructions explicitly use both `FPMR` and `FPCR`, distinguishing them from BF16/FP16/FP32/FP64 paths that only list `FPCR`. Another is the real-vs-pseudo structure: concrete instructions receive `SMEPseudo2Instr<..., 1>`, while pseudo forms map back to the same real instruction with `SMEPseudo2Instr<..., 0>`. The aliases provide assembly spelling for indexed ZA forms while preserving the underlying encoded operand structure.
