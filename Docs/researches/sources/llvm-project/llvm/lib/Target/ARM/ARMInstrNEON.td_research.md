# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMInstrNEON.td

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Target/ARM/ARMInstrNEON.td`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/ARM/ARMInstrNEON.td/chunk-93c8e5bfe8e8-00001-of-00002_research.md` |
| 2 | 262144-454958 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/ARM/ARMInstrNEON.td/chunk-93c8e5bfe8e8-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-93c8e5bfe8e8-00001-of-00002`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMInstrNEON.td`

This TableGen file defines a large part of the ARM NEON backend instruction surface: assembler operands, SelectionDAG nodes, instruction classes, multiclasses, concrete instruction records, aliases, and pattern matching for NEON code generation/disassembly. This chunk covers NEON operands, vector load/store families, many arithmetic/multiply/compare/bitwise instruction definitions, and newer extensions such as dot product, integer matrix multiply, complex arithmetic, and FP16 FML.

Important configuration and symbols include NEON-specific immediate operands such as `nModImm`, `nImmSplatI8/I16/I32/I64`, `nImmVMOVI32`, replicate immediate classes, and vector lane operands `VectorIndex8/16/32/64`. Register-list operands like `VecListOneD`, `VecListDPair`, `VecListFourQ`, all-lanes variants, and indexed variants are wired to parser/render/print hooks such as `parseVectorList`, `addVecListOperands`, `addVecListIndexedOperands`, and `printVectorList*`.

The file defines SelectionDAG nodes for NEON-specific operations, including `NEONvtst`, shift/narrow/rounding/saturating shift nodes, `NEONvbsp`, `NEONvext`, `NEONzip`, `NEONuzp`, `NEONtrn`, `NEONvtbl1`, and `NEONvtbl2`. It also defines alignment-sensitive `PatFrag`s such as `dword_alignedload`, `word_alignedstore`, and `non_word_alignedload`, which are later used to select specific `vld1`/`vst1` forms for aligned and unaligned accesses.

The load/store section is extensive. It defines real and pseudo forms for `VLD1` through `VLD4`, lane loads `VLD*LN`, duplicate loads `VLD*DUP`, and matching store families `VST1` through `VST4` plus lane stores. Pseudo classes such as `VLDQPseudo`, `VLDQQPseudo`, `VLDQQQQPseudo`, `VSTQPseudo`, and their writeback variants model multi-register operands that are expanded after register allocation. Many definitions set `mayLoad`, `mayStore`, `hasSideEffects = 0`, and register-allocation constraints like `hasExtraDefRegAllocReq` or `hasExtraSrcRegAllocReq`.

Instruction-class infrastructure starts with generic NEON two-register and three-register classes: `N2VD`, `N2VQ`, `N3VD`, `N3VQ`, intrinsic variants, narrow/long/wide variants, scalar-lane forms, shift-by-immediate forms, and tied-destination multiply-accumulate forms. These classes encode operand lists, instruction itineraries, assembly strings, DAG patterns, commutability, and two-operand alias constraints.

Multiclasses provide systematic expansion across vector widths and element sizes. Examples include `N2V_QHS_cmp`, `N3V_QHS`, `N3V_QHSD`, `N3VInt_QHS`, `N3VL_QHS`, `N3VW_QHS`, `N3VMulOp_QHS`, `N2VShL_QHSD`, and `N2VNSh_HSD`. They reduce duplication by generating `DPR` and `QPR` forms over `i8/i16/i32/i64`, plus selected `f16/f32` forms gated by predicates.

Concrete instruction definitions visible here include vector arithmetic (`VADD`, `VADDL`, `VADDW`, `VHADD`, `VRHADD`, `VQADD`, `VADDHN`, `VSUB`, `VSUBL`, `VSUBW`, `VQSUB`), multiply families (`VMUL`, `VMULL`, `VMLA`, `VMLAL`, `VMLS`, `VMLSL`, `VQDMULH`, `VQRDMULH`, `VQDMULL`, `VQDMLAL`, `VQDMLSL`), fused FP operations (`VFMA`, `VFMS`), comparisons (`VCEQ`, `VCGE`, `VCGT`, `VACGE`, `VACGT`, `VTST`), and bitwise operations (`VAND`, `VEOR`, `VORR`, immediate `VORR`, `VBIC`, `VORN` begins at the chunk end).

Extension-gated definitions use predicates such as `HasNEON`, `HasFullFP16`, `HasVFP4`, `UseFusedMAC`, `UseFPVMLx`, `HasDotProd`, `HasMatMulInt8`, `HasV8`, `HasAES`, `HasV8_1a`, `HasV8_3a`, and `HasFP16FML`. Endianness-specific patterns use `IsLE` and `IsBE`, especially for unaligned `f64`/`v2f64` load-store lowering.

Integration-wise, this file is central to LLVM ARM backend instruction selection and MC layer generation. The records feed TableGen-generated instruction descriptors, assembler/disassembler matching, decoder namespaces, scheduling models, post-encoding hooks, and SelectionDAG pattern selection. It depends heavily on ARM backend TableGen classes and symbols not shown in the chunk, including `NLdSt`, `NLdStLn`, `N2V`, `N3V`, `N1ModImm`, register classes like `DPR/QPR/DPair/QQPR/QQQQPR`, address modes like `addrmode6*`, intrinsics such as `int_arm_neon_*`, and custom decoder/parser/printer methods implemented elsewhere.

Key risks are encoding fragility and pattern overlap. Many records manually assign instruction bits (`Inst{...}`), lane bits, register high bits, decoder methods, and namespace overrides; small changes can silently corrupt assembly, disassembly, or codegen. The pseudo-instruction families rely on post-register-allocation expansion and explicit constraints, so register class or tied-operand mistakes can create invalid register allocation. Immediate and lane operand ranges must stay synchronized with parser predicates and encoding transforms. Endianness-specific unaligned load/store patterns are especially easy to break if generalized incorrectly.

Study notes: read this file as layered TableGen infrastructure rather than a flat instruction list. First understand operands and vector-list parsing, then the load/store pseudo expansion model, then the generic `N2V`/`N3V` classes, then the multiclasses that generate concrete forms. When tracing a specific mnemonic, follow `defm` expansion through its multiclass and base class to find operand shape, encoding bits, predicates, scheduling, and DAG pattern.

### Chunk 2: `chunk-93c8e5bfe8e8-00002-of-00002`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMInstrNEON.td`

This chunk is a large TableGen slice of LLVM’s ARM NEON instruction descriptions. It defines real instructions, pseudo-instructions, instruction-selection patterns, assembler aliases, decoder routing, and subtarget feature predicates for many NEON/vector operations.

**Purpose and scope:** covers bitwise ops, absolute difference, min/max, pairwise ops, reciprocal estimates, shifts, abs/neg/count, moves, lane extract/insert, duplicate, narrow/extend, conversions, reverse/shuffle/table lookup, ARMv8 rounding/crypto, scalar FP lowering through NEON, endian-sensitive bitcasts, extending-load combines, assembler pseudo forms for structure loads/stores, and ARMv8.6 BF16 instructions.

**Important symbols and patterns:**
- `VMVN*`, `VMOV*`, `VORN*`, `VBSL*`, `VBIF*`, `VBIT*`, `VBSP*`: bitwise/move/select instructions, including rematerializable immediates and pseudo selection to avoid TwoAddress copy insertion.
- `VABD*`, `VABDL*`, `VABA*`, `VABAL*`, `VMAX*`, `VMIN*`, `VMAXNM*`, `VMINNM*`: arithmetic comparison families, with integer, `f32`, `f16`, ARMv8 numeric-min/max variants.
- `VPADD*`, `VPADDL*`, `VPADAL*`, `VPMAX*`, `VPMIN*`: pairwise operations.
- `VRECPE*`, `VRECPS*`, `VRSQRTE*`, `VRSQRTS*`: reciprocal and reciprocal-square-root estimate/step intrinsics.
- `VSHL*`, `VSHR*`, `VSHLL*`, `VSHRN*`, `VRSH*`, `VQSH*`, `VSRA*`, `VSLI`, `VSRI`: immediate/register, rounding, saturating, narrowing, long, and accumulate shift forms.
- `VGETLN*`, `VSETLN*`, `VDUP*`, `VDUPLN*`: lane transfer and splat operations between GPR/HPR/SPR/DPR/QPR classes.
- `VCVT*`, `VCVT_FPI`, `VRINT_FPI`: vector conversions and ARMv8 rounding forms, including `f16`, fixed-point aliases with `#0`, and half/single conversions.
- `VREV64*`, `VREV32*`, `VREV16*`, `VEXT*`, `VTRN*`, `VUZP*`, `VZIP*`, `VTBL*`, `VTBX*`: shuffle, extraction, table lookup, and table extension support.
- `AES*`, `SHA*`: ARMv8 crypto instruction definitions gated by `HasAES` / `HasSHA2`.
- `BF16VDOT*`, `VMMLA`, `VBF16MAL*`, `BF16_VCVT`: ARMv8.6 BF16 dot/matrix/multiply-accumulate/conversion instructions.

**Configuration and predicates:** instruction availability is heavily controlled with `Requires` and `Predicates`, especially `HasNEON`, `HasFullFP16`, `HasFP16`, `HasBF16`, `HasV8`, `HasFPARMv8`, `HasAES`, `HasSHA2`, `HasZCZ`, `IsLE`, `IsBE`, `HasFastVGETLNi32`, `HasSlowVGETLNi32`, `HasFastVDUP32`, and `HasSlowVDUP32`. Some ARMv8 encodings use `PostEncoderMethod = "NEONThumb2V8PostEncoder"` and decoder namespaces such as `v8NEON`, `v8Crypto`, and `VFPV8`.

**Dependencies visible in the chunk:** relies on many TableGen base classes and operands defined elsewhere, including `N1ModImm`, `N2V*`, `N3V*`, `NVDup`, `NVGetLane`, `NVSetLane`, `PseudoNeonI`, `ARMPseudoExpand`, `NEONInstAlias`, `NEONDataTypeAsmPseudoInst`, register classes like `DPR`, `QPR`, `GPR`, `SPR`, `HPR`, and selection DAG nodes/intrinsics such as `ARMvmovImm`, `ARMvshlImm`, `NEONvext`, `int_arm_neon_*`, `ARMVectorRegCastImpl`.

**Integration role:** this file feeds LLVM TableGen to generate ARM instruction encoders/decoders, asm parser aliases, disassembler namespaces, instruction-selection rules, register constraints, and pseudo expansion metadata. The numerous `Pat` entries connect LLVM IR/SelectionDAG vector operations and ARM NEON intrinsics to concrete instructions or pseudo-instructions.

**Risks and sharp edges:**
- Encoding bits are often manually assigned through `Inst{...}`; small bit mistakes can silently break assembler/disassembler behavior.
- Predicate combinations are subtle, especially `HasNEON` with `HasFullFP16`, `HasBF16`, ARMv8-only operations, and fast/slow microarchitecture alternatives.
- Endianness handling is explicit and duplicated; BE bitcasts and extending-load patterns insert `VREV*` operations and are easy to regress.
- Alias coverage is broad and can conflict with immediate parsing, datatype suffixes, Q-register mnemonic aliases, or GAS compatibility behavior.
- Pseudos such as `VBSP*`, `VTBL3Pseudo`, `VTBX4Pseudo`, and structure load/store asm pseudos depend on later expansion or custom parser handling.

**Study notes:** read this as a declarative contract between LLVM’s ARM backend and TableGen. For any instruction family, track four things together: encoding template, register class shape, feature predicate, and DAG/alias pattern. The most fragile areas in this chunk are lane-index encoding, immediate canonicalization between `VMOV`/`VMVN`, endian-specific bitconvert lowering, and BF16/FP16 feature gating.
