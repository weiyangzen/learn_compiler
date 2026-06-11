# Research: sources/llvm-project/llvm/lib/Target/ARM/ARMInstrMVE.td

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Target/ARM/ARMInstrMVE.td`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/ARM/ARMInstrMVE.td/chunk-61c1594e77bb-00001-of-00002_research.md` |
| 2 | 262144-330688 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/ARM/ARMInstrMVE.td/chunk-61c1594e77bb-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-61c1594e77bb-00001-of-00002`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMInstrMVE.td`

**Purpose:** TableGen description for ARM M-profile Vector Extension (MVE/Helium) instruction definitions, operand forms, encodings, assembly parsing/printing hooks, decoder hooks, aliases, and instruction-selection patterns. This chunk covers the start of the file through non-interleaving load/store setup.

**Important symbols/configuration:**
- Operand/parser definitions: `vpt_mask`, restricted predicate operands (`pred_basic_i/u/s/fp`), vector list operands (`VecList2Q`, `VecList4Q`), immediate addressing forms (`taddrmode_imm7`, `t2addrmode_imm7`, `mve_addr_rq_shift`, `mve_addr_q_shift`).
- Type model: `MVEVectorVTInfo` centralizes vector VT, doubled VT, predicate VT, encoding size, suffixes, signedness, and lane width. Instances define integer, signed/unsigned, floating, and polynomial vector variants.
- Base instruction classes: `MVE_MI`, `MVE_p`, `MVE_f`, `MVE_MI_with_pred`, `MVE_VMOV_lane_base`, plus many family-specific bases for scalar shifts, reductions, vector ALU, shifts, comparisons, vector-scalar ops, lane moves, and load/store forms.
- Predicate/tail-predication metadata appears frequently: `validForTailPredication`, `horizontalReduction`, `doubleWidthResult`, `retainsPreviousHalfElement`, `VecSize`, `DecoderNamespace = "MVE"`.
- Feature gating is explicit via `Requires<[HasMVEInt]>`, `Predicates = [HasMVEInt]`, `HasMVEFloat`, `HasV8_1MMainline`, `HasFPRegsV8_1M`, and `HasFullFP16`.
- Pattern helpers: `MVE_TwoOpPattern`, `MVE_TwoOpPatternDup`, `MVE_shift_imm_patterns`, `MVE_VSHRN_patterns`, and many multiclasses generate repeated unpredicated/predicated ISel rules.

**Dependencies/integration:**
- Relies on ARM backend TableGen infrastructure: `Thumb2I`, `Thumb2XI`, register classes such as `MQPR`, `VCCR`, `rGPR`, `tGPREven`, `tGPROdd`, `MQQPR`, `MQQQQPR`.
- Depends on ARM-specific SDNodes/intrinsics such as `ARMvcmp`, `ARMvdup`, `ARMvshlu`, `ARMvmovImm`, `int_arm_mve_*`, and custom ARMISD nodes like `ARMISD::VADDVs`, `VADDLV*`, `VMLAV*`, `PREDICATE_CAST`, `VMOVN`, `VCVTN`, `VCVTL`.
- Encoding/decoding and asm support are delegated to named C++ hooks: examples include `DecodeMVEVCMP`, `DecodeMVEOverlappingLongShift`, `DecodeMVEModImmInstruction`, `DecodeMVEVADCInstruction`, `getT2AddrModeImmOpValue`, `printVPTMask`, and `parseVectorList`.
- Generated records feed LLVM’s ARM assembler/disassembler, MC layer, instruction selector, and machine instruction descriptions.

**Major instruction areas visible:**
- Scalar MVE shifts: `MVE_SQSHL`, `MVE_SRSHR`, `MVE_UQSHL`, long shift variants, saturating/rounding variants.
- Horizontal reductions: `VABAV`, `VADDV`, `VADDLV`, min/max reductions, multiply-accumulate reductions (`VMLADAV`, `VMLALDAV`, aliases such as `vmlav`, `vmlalv`).
- Vector arithmetic/logical ops: `vadd`, `vsub`, `vmul`, `vqadd`, `vqsub`, `vabd`, `vhadd`, `vhsub`, `vrhadd`, `vand`, `vorr`, `veor`, `vbic`, `vorn`, `vmvn`.
- Lane/scalar movement: `VDUP`, `VMOV` lane extract/insert, 64-bit GPR pair moves to/from Q registers.
- Immediate/vector shifts and narrows/widens: `VMOVL`, `VSHLL`, `VSHRN`, `VRSHRN`, `VQSHRN`, `VQSHRUN`, `VQRSHRUN`, `VSHL`, `VSHR`, `VSRI`, `VSLI`.
- Floating-point MVE: `VRINT*`, `VADD/VSUB/VMUL`, `VFMA/VFMS`, complex ops `VCMLA`, `VCMUL`, `VCADD`, FP `VABD`, `VCVT`, FP abs/neg, min/max-number variants.
- Comparisons and predicates: `VCMP` vector/vector and vector/scalar, integer and FP compare lowering, predicate logical ops via GPR fallback, predicate casts and predicate loads.
- Interleaving load/store generation: nested `foreach` creates `VLD2/VLD4` and `VST2/VST4` staged variants with optional writeback; store patterns lower `int_arm_mve_vst2q`, `int_arm_mve_vst4q`, `MVEVST2UPD`, `MVEVST4UPD`.

**Risks/fragile areas:**
- Many encodings are manually assigned bit-by-bit; small bit-field mistakes can silently produce wrong assembler/disassembler behavior.
- Several instructions need custom decoders because operands are implicit or encodings overlap, especially `VCMP`, long shifts, `VADC/VSBC`, `VCTP`, modified immediates, and pair `VMOV`.
- Predicate handling is subtle: `vpred_r` vs `vpred_n`, inactive operands, `zero_reg`, and VPT suffix placement all affect correctness.
- Tail predication flags on horizontal reductions and partial-lane/narrowing instructions require backend passes to respect inactive-lane semantics.
- Pattern generation is dense and highly parametric; `!cast` name construction makes record naming part of the contract.
- Some FP patterns are guarded by `HasMVEInt` in visible code for shared MQPR/lane movement paths; this may be intentional but is worth checking carefully when changing feature predicates.

**Study notes:**
- Start with `MVEVectorVTInfo`; most multiclasses derive suffixes, element sizes, predicate VTs, signedness, and doubled result types from it.
- `MVE_p` is the key predicated instruction wrapper: it appends VPT operands and formats mnemonics so predication suffixes appear before type suffixes.
- For each instruction family, read the base class first, then the multiclass that instantiates type variants, then the `Pat` rules.
- ISel patterns generally cover three forms: ordinary LLVM DAG op, ARM/MVE intrinsic, and predicated intrinsic or `vselect` form.
- Aliases are not cosmetic only; they preserve alternate ARM assembly spellings such as `vmlav`, `vmlalv`, `vrmlalvh`, and ignored suffixes on bitwise ops.

### Chunk 2: `chunk-61c1594e77bb-00002-of-00002`

## `sources/llvm-project/llvm/lib/Target/ARM/ARMInstrMVE.td`

This chunk defines a large part of ARM MVE TableGen instruction coverage: predicable vector loads/stores, gather/scatter forms, VPT predicate setup, predicate select/not operations, low-overhead tail-predicated loop instructions, MVE memcpy/memset pseudos, spill/reload pseudos, and selection patterns for vector memory operations and bitcasts.

Important symbols and structure:

- `MVE_VLDRSTR_base` is the common predicable load/store encoding base. It sets instruction bits, `mayLoad`, `mayStore`, `hasSideEffects = 0`, and `validForTailPredication = 1`.
- `MVE_VLDRSTR_cs` and `MVE_VLDRSTR_cw` split contiguous same-size transfers from widening/narrowing transfers because their encodings differ.
- `MVE_VLDRSTR_*_m` multiclasses generate normal, pre-index, and post-index variants, including decoder hooks such as `DecodeMVE_MEM_1_pre`, `DecodeMVE_MEM_2_pre`, and `DecodeMVE_MEM_3_pre`.
- Gather/scatter forms are split into `[Rn,Qm]` offset-vector addressing via `MVE_VLDRSTR_rq` and `[Qm,#imm]` base-vector addressing via `MVE_VLDRSTR_qi`.
- Intrinsic selection patterns map `int_arm_mve_vldr_gather_*` and `int_arm_mve_vstr_scatter_*` nodes to the concrete MVE instructions.
- Mnemonic aliases normalize same-size memory/vector suffix variants, e.g. signed, unsigned, integer, and float suffixes become aliases when the bits are equivalent.
- `MVE_VPT*` classes define integer, unsigned, signed, scalar-register, and floating-point VPT encodings, all defining `VPR`.
- `MVE_VPST`, `MVE_VPSEL`, and `MVE_VPNOT` model predicate-state operations. `MVE_VPSEL` is also used for vector `vselect`, predicate-to-int/float conversions, and mask materialization.
- `MVE_DLSTP_*`, `MVE_WLSTP_*`, `MVE_LETP`, and `MVE_LCTP` define MVE low-overhead/tail-predicated loop instructions.
- `MVE_MEMCPYLOOPNODE` / `MVE_MEMSETLOOPNODE` plus `MVE_MEMCPYLOOPINST` / `MVE_MEMSETLOOPINST` are custom-inserter pseudos for lowering memory loops with tail predication.
- `MQQPRStore`, `MQQQQPRStore`, `MQQPRLoad`, `MQQQQPRLoad`, and `MQPRCopy` are pseudos for stack spill/reload and Q-register copies.

Dependencies visible in the chunk include ARM TableGen base classes such as `MVE_p`, `MVE_MI`, `t2LOL`, `t2PseudoInst`, register classes like `MQPR`, `MQQPR`, `MQQQQPR`, `VCCR`, `VPR`, `GPR`, `rGPR`, `tGPR`, predicates such as `HasMVEInt`, `HasMVEFloat`, `IsLE`, `IsBE`, and many address-mode operands including `taddrmode_imm7`, `t2addrmode_imm7`, `mve_addr_rq_shift`, and `mve_addr_q_shift`.

Integration role: this file is a core instruction-selection and encoding source for LLVM’s ARM MVE backend. It feeds TableGen-generated assembler/disassembler, MC encoding, instruction definitions, aliases, and SelectionDAG pattern matching. The load/store patterns bridge LLVM IR/SelectionDAG nodes such as loads, stores, masked loads/stores, truncating stores, extending loads, gathers, scatters, and bitcasts to concrete MVE opcodes.

Risks and subtleties:

- Predicated MVE loads use `vpred_n` and zero inactive lanes; patterns rely on passthrough being zero via `ARMvmovImm 0`.
- Endianness handling is explicit. Big-endian unaligned loads/stores and many bitcasts require `MVE_VREV*` fixups, while little-endian often maps directly.
- Alignment PatFrags gate legal selection for 16/32-bit memory operations; incorrect alignment predicates could select invalid or suboptimal instructions.
- Gather/scatter scaled vs unscaled naming is encoded by `_u` suffixes for wider-than-byte memory sizes, but byte variants intentionally have no separate scaled form.
- Writeback variants have extra output operands and constraints such as `$addr.base = $wb`; these must remain consistent with decoder methods and operand definitions.
- Some pseudos use custom inserters and define `CPSR`, so lowering correctness depends on later C++ backend code not visible here.

Study notes: read this chunk as a TableGen compression layer. Most concrete instructions come from multiclasses, so understanding `MVE_VLDRSTR_base`, address operand classes, and `MVEVectorVTInfo` use is more important than reading each `defm` individually. Pay particular attention to where patterns require zero passthrough, where `HasMVEInt` is used even for some float-shaped vector operations, and where BE/LE pattern blocks intentionally diverge.
