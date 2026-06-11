# Research: sources/llvm-project/clang/include/clang/Basic/arm_mve_defs.td

Source group: `group-004795-159e7ede6c3a`
Grouped report: `Docs/researches/groups/group-004795-159e7ede6c3a_research.md`

## `sources/llvm-project/clang/include/clang/Basic/arm_mve_defs.td`
- Purpose: defines the DSL and type/codegen infrastructure consumed by `arm_mve.td`.
- Important symbols/configuration:
  - Builder layer: `IRBuilder`, `IRFunction`, `CGHelperFn`, `CGFHelperFn`, `IRIntBase`, `IRInt`, `strictFPAlt`, `CustomCodegen`.
  - Codegen DAG primitives: `seq`, `unsignedflag`, `bitsize`, `address`, plus concrete builder defs like `load`, `store`, `masked_load`, `splat`, `vreinterpret`, `vrev`.
  - Type system: `PrimitiveType`, `VecOf`, `PredOf`, `MultiVector`, `Ptr/CPtr`, `CopyKind`, `DoubleSize/HalfSize`, `UVector/SVector`, `DblVector`, `HalfVector`.
  - Immediate system: `Immediate`, `IB_*` bounds, predefined forms like `imm_1toN`, `imm_lane`, `imm_mem7bit`, `imm_simd_*`.
  - Naming system: `PolymorphicNameType` variants (`PNT_Type`, `PNT_NType`, `PNT_WBType`, etc.), `Intrinsic`, `NameOverride`, `IntrinsicMX`, `IntrinsicMXNameOverride`.
  - Convenience type lists in `T` and boolean DAG constants in `V`.
- Dependencies: designed specifically for `clang/utils/TableGen/MveEmitter.cpp`; helper function names such as `ARMMVEVectorReinterpret`, `SignOrZeroExtend`, and `MVEImmediateShr` imply codegen support in Clang C++ sources.
- Integration role: this file is the contract between declarative MVE definitions and the TableGen backend. It decides how names are mangled, how overload sets are built, how immediates are validated, and how generated code calls into LLVM IRBuilder/helpers.
- Risks:
  - The builder/type DSL is compact but nontrivial; small changes alter many generated intrinsics.
  - `appendKind`, `overrideKindLetter`, and polymorphic suffix stripping are central to builtin naming correctness.
  - Immediate metadata (`extra`, `extraarg`) feeds later validation/generation logic; mismatches here would silently mis-specify constraints.
- Study notes: read this before `arm_mve.td`. The most valuable anchors are `Intrinsic`, `IntrinsicMX`, `IRIntBase`, and the `ComplexType` family, because almost every MVE definition composes those pieces.
