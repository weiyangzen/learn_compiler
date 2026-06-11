# Research: sources/llvm-project/llvm/lib/Target/AMDGPU/VOP3Instructions.td

Source group: `group-006467-43c98a34755c`
Grouped report: `Docs/researches/groups/group-006467-43c98a34755c_research.md`

## `sources/llvm-project/llvm/lib/Target/AMDGPU/VOP3Instructions.td`

Defines the AMDGPU VOP3 instruction family in TableGen: instruction profiles, SelectionDAG/GlobalISel patterns, pseudo/real instruction variants, and per-generation encodings from GFX6 through GFX13. It is the main bridge between generic IR/intrinsics and concrete 3-source VALU opcodes.

- **Purpose**
  - Describes VOP3 instruction shapes via reusable `VOPProfile`-based classes, then instantiates arithmetic, min/max, interpolation, lane-permute, dot, bitop3, FP8/BF8/FP4/FP6/BF6 conversion, and pseudo-scalar ops.
  - Encodes both legalization/selection behavior (`GCNPat`, `PatFrag`, `ComplexPattern`, `SDNodeXForm`, GISel predicates) and final MC opcode mappings (`defm ... Real...<opcode>`).

- **Important symbols/configuration**
  - `BITOP3_32` / `BITOP3_16`: `ComplexPattern`s selecting ternary bitwise forms from `and/or/xor`.
  - `ptradd_commutative`: pattern fragment normalizing `ptradd` operand order so 3-op folds can match regardless of commutation.
  - `VOP_F32_F32_F32_F32_VCC`, `VOP_F64_F64_F64_F64_VCC`, `VOP3b_Profile`, `VOP3_INTERP`, `VOP3_INTERP16`: profile classes for special operand layouts, implicit VCC, interpolation, and dual-destination VOP3b forms.
  - `getInterp16Asm` / `getInterp16Ins`: assemble operand/asm forms for 16-bit interp ops based on `HasSrc2`, `HasOMod`, `OpSel`.
  - `ThreeOpFragSDAG` / `ThreeOpFrag`: central fold logic for combining nested binary IR ops into VOP3 ternary instructions, including divergence and constant-bus checks; GISel has a separate bank-aware predicate.
  - `shl_0_to_4`, `IsPow2Plus1`, `Log2_32`: small matcher/xform utilities enabling folds into `V_LSHL_ADD_*`.
  - Large families of profile classes for packed/scale conversions:
    - `VOP3_CVT_PK_F8_F32_Profile*`
    - `VOP3_CVT_SR_F8_*`
    - `VOP3_CVT_SCALE*`
    - `VOP3_CVT_SCALEF32_PK_F864_Profile`
    - These configure tied operands, `op_sel`, byte-select semantics, fake16/true16 variants, and custom source register classes.
  - `VOP3_PERMLANE_*` profiles plus `PermlanePat*`: model convergent lane-permute instructions with tied destination input.
  - `VOP3_BITOP3_Profile`: specializes encoding for explicit `bitop3` immediate packing.
  - `VOP3_DOT_Profile*`: dot-product definitions, with custom modifier handling for bf16/fake16/true16.
  - `VOP_Pseudo_Scalar*` and `PseudoScalarPatF16`: pseudo-scalar transcendental operations executed through VOP3 syntax but selecting scalar-style behavior.

- **Dependencies and integration role**
  - Heavily depends on previously defined AMDGPU TableGen infrastructure: `VOPProfile`, `VOP3_Profile`, `VOP3Inst`, `VOP3Inst_t16`, `VOP3Inst_t16_with_profiles`, `VOP3_Pseudo`, `GCNPat`, operand classes, subtarget predicates, sched classes, and encoding multiclasses.
  - Consumes AMDGPU-specific SDNodes/intrinsics such as `int_amdgcn_*`, `AMDGPUdiv_fixup`, `AMDGPUmul_u24`, `AMDGPUbfe_*`, `AMDGPUfmin3`, etc., making this file a key selector from IR/intrinsics to machine instructions.
  - Integrates subtarget feature gating (`HasMadU32Inst`, `Has16BitInsts`, `HasFP8ConversionInsts`, `isGFX9Plus`, `isGFX1250Plus`, `isWave32`, etc.) with scheduling/semantic flags (`SchedRW`, `ReadsModeReg`, `Uses`, `IsDPMACCInstruction`, `mayRaiseFPException`, `Constraints`).
  - Final `defm ... Real...` blocks are ABI/binary-tooling relevant: they assign exact opcodes, encoding families, parser aliases, and per-generation decoder namespaces.

- **Notable instruction families covered**
  - Classic arithmetic and min/max: `V_MAD_*`, `V_FMA_*`, `V_MIN3/MAX3/MED3`, `V_ADD3_U32`, `V_XAD_U32`, `V_LSHL_ADD_*`, `V_AND_OR_B32`, `V_OR3_B32`, `V_XOR3_B32`.
  - Division helpers using implicit condition state: `V_DIV_FMAS_*`, `V_DIV_SCALE_*`, `V_DIV_FIXUP_*`.
  - Interpolation: `V_INTERP_P1/P2/MOV_*`, including f16 ops with `op_sel` and legacy ordering quirks.
  - Packed and scaled low-precision conversions: FP8/BF8/FP4/FP6/BF6 convert/pack/unpack/scalef32 instructions, including gfx1250+/gfx13 expansions.
  - Lane permutation: `V_PERMLANE16*`, `V_PERMLANE*_VAR`, wave32-only broadcast/up/down/xor/index forms.
  - Bit operations: `V_BITOP3_B16/B32`, `V_ALIGNBIT_B32`, `V_ALIGNBYTE_B32`.
  - Tensor conversion LUT helpers: `V_PERM_PK16_B4/B6/B8_U4`.
  - Dot products and pseudo-scalar trans ops.

- **Risks / tricky areas**
  - This file is predicate-dense; correctness depends on subtle feature combinations like `True16Predicate`, `SubtargetPredicate`, `OtherPredicates`, and wave-size gating. Small predicate mistakes can silently select wrong encodings.
  - Multiple instructions reuse mnemonics across generations or expose aliases (`v_add_nc_i32`, `v_mad_u16`, legacy vs non-legacy forms), so asm/parser and disassembler behavior is easy to regress.
  - Several comments flag semantic uncertainty or hardware quirks:
    - `mayRaiseFPException = 0` is marked “suspicious” in some places.
    - `V_DIV_FMAS_*` is called out as a special VOP implicitly reading `VCC`.
    - FP4/FP8 scale ops have non-standard `op_sel` usage, often repurposing dst/src bits or dummy operands.
    - `V_MAD_U64_U32` has GFX11 intra-forwarding bug workarounds with different instruction variants and `@earlyclobber`.
  - `ThreeOpFrag` deliberately restricts folds using divergence and constant-bus heuristics; changing these conditions affects both performance and legality.
  - True16 vs fake16 vs non-true16 paths are repeated throughout; adding new 16-bit ops requires careful consistency across profiles, patterns, and encodings.

- **Study notes**
  - Read this file in layers: profile classes first, then pseudo instruction definitions, then `GCNPat` selection rules, then bottom encoding blocks.
  - For any opcode, trace four things: profile (`VOP3_Profile...`), selector pattern (`GCNPat`/intrinsic), feature gate (`SubtargetPredicate`/`OtherPredicates`), and real encoding (`defm ... Real...`).
  - The FP8/BF8/FP4/FP6/BF6 sections are effectively a separate subsystem inside this file; they are dominated by operand packing, tied destinations, and `op_sel`/byte-select translation helpers rather than arithmetic semantics.
  - The bottom half is especially important for assembler/disassembler or ABI tooling work because it maps pseudo names to exact opcode numbers and encoding families.
