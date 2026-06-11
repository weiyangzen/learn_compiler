# Research: sources/llvm-project/llvm/lib/Target/AArch64/AArch64SVEInstrInfo.td

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SVEInstrInfo.td`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AArch64/AArch64SVEInstrInfo.td/chunk-380b92d5e523-00001-of-00002_research.md` |
| 2 | 262144-324651 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/AArch64/AArch64SVEInstrInfo.td/chunk-380b92d5e523-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-380b92d5e523-00001-of-00002`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SVEInstrInfo.td`

This TableGen chunk defines a large part of LLVM’s AArch64 SVE/SVE2/SME instruction-selection surface: custom `AArch64ISD` SDNodes, pattern fragments, instruction multiclass instantiations, aliases, pseudos, and DAG-to-machine-instruction patterns for scalable vectors and predicates.

Purpose: map LLVM DAG operations, AArch64 SVE intrinsics, masked memory ops, vector arithmetic, reductions, conversions, predicate ops, and scalable-vector addressing idioms onto AArch64 SVE-family machine instructions.

Important symbols and configuration:
- SDNode type profiles: `SDT_AArch64_LD1`, `SDT_AArch64_GATHER_*`, `SDT_AArch64_ST1`, `SDT_AArch64_SCATTER_*`, `SDT_AArch64Arith`, `SDT_AArch64FMA`, `SDT_AArch64FCVT`, `SDT_AArch64PTest`.
- Core SDNodes: `AArch64ld1_z`, `AArch64ldff1_z`, `AArch64st1`, gather/scatter variants, predicated arithmetic nodes, reductions, `AArch64dup_mt`, `AArch64splice`, `reinterpret_cast`.
- Naming convention is explicit and important: `_m<n>` means inactive lanes merge from operand `n`; `_mt` means passthrough merge; `_z` means zeroing; `_p` means predicated.
- Predicates gate instruction availability: `HasSVE`, `HasSVE_or_SME`, `HasSVE2_or_SME`, `HasSVE2p1`, `HasBF16`, `HasMatMulInt8`, `HasMatMulFP32`, `HasMatMulFP64`, `UseExperimentalZeroingPseudos`, `UseScalarIncVL`, `NoUseScalarIncVL`, `IsLE`, `HasNEON`, etc.
- Memory coverage is extensive: contiguous loads/stores, non-faulting and first-faulting loads, LD1R/LD1RQ/LD1RO replicate forms, structured LD/ST 2/3/4, gather/scatter, non-temporal loads/stores, prefetches, predicate/vector fill-spill pseudos.
- Arithmetic coverage includes integer/floating binary ops, shifts, reductions, FMA/MLS/MAD variants, dot products, matrix multiply, BF16 conversions/dot products, comparisons, count/inc/dec by VL, predicate logic, permutation/extract/insert/concat/splice patterns.
- Pseudos such as `LDR_ZZXI`, `STR_ZZXI`, `LDR_PPXI`, and strided-contiguous variants are marked for later expansion, with comments naming `AArch64ExpandPseudoInsts`.

Dependencies:
- Relies heavily on multiclasses and operands defined outside this chunk, such as `sve_mem_cld_si`, `sve_int_bin_pred_arit_0`, `sve_fp_2op_p_zds`, register classes like `ZPR*`, `PPR*`, address patterns like `am_sve_regreg_lsl*`, immediates like `simm4s1`, and intrinsics like `int_aarch64_sve_*`.
- Integrates with SelectionDAG concepts: `Pat`, `PatFrag`, `PatFrags`, `ComplexPattern`, `SDTypeProfile`, `SDNPHasChain`, `SDNPMayLoad`, `SDNPMayStore`.
- Uses LLVM generic DAG ops such as `masked_sdiv`, `masked_udiv`, `partial_reduce_*`, `vector_insert_subvec`, `extract_subvector`, `vscale`, `get_active_lane_mask`, `find_last_active`.

Integration role:
- This is a target-backend instruction-selection definition file. It bridges LLVM IR/intrinsics/lowered DAG nodes to AArch64 SVE encodings and pseudos.
- The many `defm` multiclass instantiations generate instruction records, assembly syntax, encodings, and matching behavior through TableGen.
- Pattern complexity is used to choose preferred lowering forms, especially for addressing modes, `vscale` arithmetic, replicate loads, unpredicated load/store alternatives, and optimized extracts/inserts.
- Feature predicates allow the same source to serve baseline SVE, SVE2, SVE2.1, SME-compatible forms, BF16, and matrix-multiply extensions.

Risks:
- Pattern overlap is high. `AddedComplexity`, predicate scopes, and `_UNDEF`/passthrough/zeroing distinctions are critical; small changes can silently alter instruction selection quality or correctness.
- Inactive-lane semantics are easy to break. The file distinguishes zeroing, passthrough, merge-from-operand, and unspecified inactive lanes.
- Endianness-sensitive bitcasts are guarded by `IsLE`; adding similar patterns without endian gates could miscompile big-endian targets.
- Memory patterns encode subtle addressing legality: scaled vs unscaled, signed vs unsigned extension, vector-base vs scalar-base, and element-size-specific immediates.
- The chunk ends mid-definition at `defm UQRSHL_ZPZZ  : sve_`, so SVE2 shift-related definitions are incomplete in this view.

Study notes:
- Start by understanding the SDNode naming convention comment; it explains much of the file’s structure.
- Read memory sections by addressing family: contiguous, gather/scatter, non-temporal, structured, replicate, and prefetch.
- For arithmetic, separate destructive predicated forms (`*_ZPmZ`) from zeroing pseudos (`*_ZPZZ`) and unpredicated forms (`*_ZZZ`).
- When tracing a generated instruction, follow `defm NAME : multiclass<...>` into the referenced multiclass definition elsewhere, then come back to the `Pat` users here.
- For correctness work, pay special attention to `Predicates`, `AddedComplexity`, and whether a pattern preserves inactive lanes or intentionally uses `undef`.

### Chunk 2: `chunk-380b92d5e523-00002-of-00002`

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64SVEInstrInfo.td`

Partial TableGen fragment defining a large tail portion of AArch64 SVE/SVE2-family instruction records, pseudo-instructions, aliases, and SelectionDAG patterns. The file is backend source: it feeds LLVM TableGen to generate assembler/disassembler metadata, instruction encodings, predicates, register constraints, and instruction-selection rules.

Purpose and scope:
- Defines SVE2 integer, floating-point, crypto, memory, predicate, permutation, narrowing/widening, dot-product, FP8, BFloat16, SVE2.1/2.2/2.3, SME-related, and checked pointer arithmetic instructions.
- Uses `let Predicates = [...]` blocks heavily to gate instructions by architectural features such as `HasSVE2_or_SME`, `HasSVE2`, `HasSVEAES`, `HasSVESM4`, `HasSVE2p1_or_SME2`, `HasSVE2p2_or_SME2p2`, `HasFP8`, `HasCPA`, and streaming/non-streaming variants.
- Connects LLVM IR/intrinsic/pseudo operations to concrete AArch64 instructions with `Pat` records.

Important symbols and configuration:
- Many `defm` records instantiate multiclasses such as `sve2_wide_int_arith_long`, `sve2_int_bin_shift_imm_right_narrow_bottom`, `sve2_fp_pairwise_pred`, `sve2p1_mem_cld_ss_2z`, `sve2_fp8_mla`, and `sve_int_bin_pred_arit_log`.
- Important instruction groups include:
  - Saturating/rounding shifts: `SQSHL`, `UQSHL`, `SRSHR`, `URSHR`, `SQSHLU`.
  - Long/wide arithmetic: `SADDLB/T`, `UADDLB/T`, `SSUBLB/T`, `SADDWB/T`, `UADDWB/T`, `SMULLB/T`, `UMULLB/T`.
  - Narrowing/extracting operations: `SQSHRNB/T`, `UQSHRNB/T`, `SQXTNB/T`, `UQXTNB/T`.
  - FP conversion and pairwise operations: `FCVTX`, `FCVTNT`, `FCVTLT`, `FADDP`, `FMAXP`, `FMINP`.
  - Crypto extensions: `AESE`, `AESD`, `AESMC`, `AESIMC`, `PMULLB/T`, `SM4E`, `RAX1`, AES2 multi-vector forms.
  - SVE2.1/SME2 memory multi-register loads/stores: `LD1*_2Z`, `LD1*_4Z`, `ST1*_2Z`, `ST1*_4Z`, plus non-temporal variants.
  - BFloat16 and FP8 operations: `BFADD`, `BFMUL`, `BFMLA`, `BFSCALE`, `F1CVT`, `FCVTN`, `FMLALB`, `FDOT`, `FMMLA`.
  - Checked pointer arithmetic: `ADD_ZZZ_CPA`, `SUB_ZZZ_CPA`, `MAD_CPA`, `MLA_CPA`.
- Zeroing pseudo support appears under `UseExperimentalZeroingPseudos`, creating alternate zeroing predicated forms such as `SQSHL_ZPZI`, `FLOGB_ZPZZ`, and BFloat16 zeroing forms.
- `PromoteNEONToSVEImm` and `PromoteNEONToSVEImmWithShift` are local TableGen classes that select SVE immediate pseudo forms for NEON vector operations when the immediate pattern is compatible.

Dependencies:
- Depends on TableGen multiclasses, register classes, predicates, value types, pattern operators, and intrinsics defined elsewhere in the AArch64 backend.
- Visible dependencies include register classes like `ZPR64`, `ZPR8`, `ZPR16`, `ZPR32`, `PNR`, aggregate register classes like `ZPR2`, `ZPR2Mul2`, `ZPR4Mul4`, and operand classes like `GPR64shifted8`.
- Selection patterns reference LLVM/AArch64 SDNodes and intrinsics such as `partial_reduce_umla`, `partial_reduce_smla`, `partial_reduce_fmla`, `clmul`, `AArch64ext`, `int_aarch64_sve_*`, and `AArch64*` pseudo/operators.

Integration role:
- This fragment is central to LLVM AArch64 instruction selection for modern SVE/SVE2/SME feature sets.
- The `defm` records likely expand into concrete instruction definitions used by codegen, assembly parsing/printing, disassembly, scheduling, and MC encoding.
- `Pat` rules bridge higher-level vector DAG operations and target intrinsics to optimal machine instructions, including fused widening reductions, polynomial multiply lowering, bitwise pseudo lowering, and multi-vector store lowering.
- Predicate blocks enforce architectural legality, including differences between base SVE2, SME, SVE2.1/2.2/2.3, streaming SVE, crypto extensions, FP8 extensions, and checked pointer arithmetic.

Risks:
- Predicate gating is high risk: a wrong feature predicate can expose illegal instructions, hide valid ones, or allow instructions in invalid streaming modes.
- Pattern overlaps may affect instruction selection priority. Some rules use `AddedComplexity`, destructive pseudos, subregister insertion/extraction, and aggregate register sequences, all of which can introduce subtle register allocation or selection bugs.
- Multi-vector load/store patterns rely on exact aggregate register classes and subregister indices; mismatches could silently produce invalid machine operands.
- The visible duplicate-looking `partial_reduce_fmla` pattern for `FMLALB/FMLALT` deserves careful review in full-file context before changing.
- FP8/BFloat16/SVE2p* feature areas are dense and extension-specific; tests should cover assembler, disassembler, codegen, and feature rejection paths.

Study notes:
- Read this as declarative backend source, not executable C++: `defm` instantiates instruction families, while `Pat` controls lowering.
- The most important structure is the `Predicates` block around each group; it tells when each instruction is legal.
- Instruction naming encodes operand shape: examples include `_ZZZ`, `_ZPmZ`, `_ZPzZ`, `_ZZI`, `_2Z`, `_4Z`, where suffixes distinguish vector, predicate, immediate, merging, zeroing, and multi-register forms.
- When modifying this area, inspect the multiclass definitions and generated records with TableGen output, then pair changes with targeted LLVM MC/codegen tests for both accepted and rejected feature combinations.
