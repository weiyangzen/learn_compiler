# Research: sources/llvm-project/llvm/lib/Target/Hexagon/HexagonDepMapAsm2Intrin.td

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonDepMapAsm2Intrin.td`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/Hexagon/HexagonDepMapAsm2Intrin.td/chunk-537cc7ee1ec7-00001-of-00002_research.md` |
| 2 | 262144-310036 | `Docs/researches/chunks/sources/llvm-project/llvm/lib/Target/Hexagon/HexagonDepMapAsm2Intrin.td/chunk-537cc7ee1ec7-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-537cc7ee1ec7-00001-of-00002`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonDepMapAsm2Intrin.td`

This TableGen file is an automatically generated Hexagon backend mapping from LLVM Hexagon intrinsic DAG nodes, such as `int_hexagon_A2_add`, to concrete Hexagon instruction definitions, such as `A2_add`. It is selection-pattern data rather than executable C++: each `def: Pat<...>` tells LLVM instruction selection how to lower a target intrinsic to a machine instruction when the required subtarget features are available.

Important symbols and configuration are the repeated `Pat` definitions, register classes, immediate predicate types, and feature predicates. The visible chunk covers scalar instruction families for V5, V60, V62, V65, V66, V67, and V68, plus HVX instruction families for V60, V62, and V65. Register classes include `IntRegs`, `DoubleRegs`, `PredRegs`, `HvxVR`, `HvxWR`, `HvxQR`, `ModRegs`, and `IntRegsLow8`. Immediate operands are constrained through TableGen operand predicates such as `s32_0ImmPred_timm`, `u5_0ImmPred_timm`, `u6_0ImmPred_timm`, `u3_0ImmPred_timm`, `u1_0ImmPred_timm`, and related signed/unsigned variants. Feature gates include `HasV5`, `HasV60`, `HasV62`, `HasV65`, `HasV66`, `HasV67`, `HasV68`, `UseCompound`, `UseHVXV60`, `UseHVXV62`, `UseHVXV65`, `UseHVX64B`, and `UseHVX128B`.

Several patterns are direct one-to-one mappings from intrinsic to instruction, for example arithmetic, saturating arithmetic, shifts, multiply/accumulate, floating conversion, cache/control, and vector operations. Some patterns insert conversion nodes around predicate-register values: scalar predicate-producing operations often lower through `C2_tfrpr`, while predicate operands may be converted with `C2_tfrrp`. HVX patterns commonly duplicate each intrinsic with a `_128B` variant that maps to the same instruction opcode but is gated by `UseHVX128B` instead of `UseHVX64B`.

Dependencies are all TableGen definitions declared elsewhere: intrinsic node names beginning with `int_hexagon_`, instruction records like `A2_add`, `M2_mpyi`, `V6_vaddw`, register classes, immediate predicate operand types, and subtarget feature predicates. This chunk does not define those dependencies; it only references them. The file also depends on LLVM TableGen’s `Pat` and `Requires` mechanisms.

Its integration role is in the Hexagon target instruction selector. When frontend or IR code uses Hexagon builtins/intrinsics, these patterns preserve the intended target instruction instead of relying on generic legalization. The feature predicates are ABI and codegen relevant because they prevent newer scalar or HVX instructions from being selected for older Hexagon architectures or for the wrong HVX vector length mode.

Risks are mostly generated-data correctness risks: a wrong intrinsic-to-instruction pairing silently miscompiles code using that intrinsic. The visible chunk contains non-trivial remaps such as `int_hexagon_A2_vaddb_map` to `A2_vaddub`, compare intrinsics wrapped with `C2_tfrpr`, and `int_hexagon_M7_vdmpy` mapped to `M7_dcmpyrwc`; these are intentional only if the generator’s source data says so, but they are worth auditing because names do not always match directly. Predicate conversion placement is another high-risk area. HVX 64B/128B duplication must stay aligned so the same semantic operation is selected under both vector-length modes. The chunk ends mid-pattern at `V6_vscattermw_add`, so this is only a partial view of the full file.

Study notes: treat this as generated selector metadata, not hand-maintained logic. To understand or change behavior, locate the generator or upstream instruction/intrinsic descriptions rather than editing this file directly. When debugging an intrinsic lowering issue, search for the intrinsic name here, check its register/immediate constraints, then verify the `Requires` gate matches the expected target CPU and HVX mode.

### Chunk 2: `chunk-537cc7ee1ec7-00002-of-00002`

## `sources/llvm-project/llvm/lib/Target/Hexagon/HexagonDepMapAsm2Intrin.td`

This TableGen chunk maps Hexagon HVX LLVM intrinsics to target instruction patterns using `def: Pat<...>` entries. Each pattern lowers an `int_hexagon_*` intrinsic node to a corresponding `V6_*` machine instruction, guarded by subtarget feature predicates in `Requires<[...]>`.

Important symbols and configuration:
- Intrinsic names follow `int_hexagon_V6_*`, with paired 64-byte and 128-byte variants. The `_128B` intrinsic variants usually lower to the same instruction mnemonic but require `UseHVX128B`; non-suffixed forms require `UseHVX64B`.
- Target instruction symbols are `V6_*`, for example `V6_vaddcarryo`, `V6_vmpy_qf32`, `V6_vconv_qf16_hf`, and `V6_valign4`.
- Operand register classes include `HvxVR`, `HvxWR`, `HvxQR`, `IntRegs`, `IntRegsLow8`, and `ModRegs`.
- Immediate/register operand predicates include `u2_0ImmPred_timm`.
- Feature gates include architecture/HVX-version predicates: `UseHVXV65`, `UseHVXV66`, `UseHVXV68`, `UseHVXV69`, `UseHVXV73`, `UseHVXV79`, `UseHVXV81`, plus `HasV79`.
- Floating/qfloat-related instructions often require `UseHVXQFloat` in addition to HVX width and version predicates.

Visible instruction groups:
- Tail of V65 scatter mappings: `vscattermw_add`, `vscattermwq`.
- V66 carry/rotate/saturate operations: `vaddcarryo`, `vaddcarrysat`, `vasr_into`, `vrotr`, `vsatdw`, `vsubcarryo`.
- V68 floating and qfloat-heavy HVX operations: half/single/qfloat add/sub/multiply, conversions, min/max, comparisons, neg/abs, and mixed-type multiply/accumulate forms.
- V69 narrowing/saturating arithmetic shift and multiply forms.
- V73 bfloat-related conversions, comparisons, min/max, add/sub/multiply.
- V79 qfloat extension accessors, f8/hf conversions and arithmetic, runtime multiply forms, and qfloat merge.
- V81 expanded qfloat conversion, abs/neg/log2/equality, mixed subtract, and `valign4`.

Dependencies and integration role:
- This file participates in LLVM Hexagon instruction selection. These `Pat` definitions are consumed by TableGen to generate matcher tables that select Hexagon HVX machine instructions from LLVM intrinsic DAG nodes.
- Correctness depends on separately defined intrinsic records, instruction records, register classes, operand predicates, and subtarget feature predicates. Those definitions are not visible in this chunk.
- The file bridges frontend/builtin intrinsic exposure and backend codegen: if a C/C++ Hexagon intrinsic lowers to one of these `int_hexagon_*` nodes, these patterns decide the final HVX opcode under the active CPU/HVX feature set.

Risks:
- The mapping is repetitive and easy to desynchronize: a wrong register class, missing `_128B` variant, or incorrect feature predicate would silently affect instruction selection availability.
- Some V79 entries use `HasV79` while nearby qfloat-extension entries use `UseHVXV79`; that distinction is visible but not explainable from this chunk alone, so changes should preserve the existing predicate convention unless verified elsewhere.
- QFloat gating is inconsistent by instruction family: some `hf`/`sf` operations require `UseHVXQFloat`, while similarly named `_hf_hf` or `_sf_sf` forms do not. That may be intentional based on instruction semantics, but it is a high-risk area for mechanical edits.
- Both 64B and 128B intrinsic variants lower to the same instruction symbol, so the width predicate is the main differentiator. Mis-gating could allow codegen for the wrong HVX vector length.

Study notes:
- Read each entry as: “when this intrinsic appears with these operand classes, select this Hexagon instruction if these subtarget features are enabled.”
- The suffixes encode data types and forms: `hf` half-float, `sf` single-float, `bf` bfloat, `f8` 8-bit float-like form, `qf16/qf32` qfloat forms, `_acc` accumulator forms, and `_and/_or/_xor` predicate-combine comparison forms.
- For adding or auditing an intrinsic mapping, compare the base and `_128B` pair, then check HVX version, width predicate, QFloat predicate, and operand classes together.
