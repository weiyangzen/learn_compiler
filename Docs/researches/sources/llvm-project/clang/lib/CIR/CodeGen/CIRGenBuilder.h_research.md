# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenBuilder.h

Source group: `group-004856-9a84c6ddec95`
Grouped report: `Docs/researches/groups/group-004856-9a84c6ddec95_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenBuilder.h`

- **Purpose:** Declares the CIR-specific codegen builder API layered on top of `cir::CIRBaseBuilderTy`. It centralizes type creation, constant helpers, pointer/address helpers, record construction, memory ops, vector ops, class-address ops, and selected intrinsic wrappers.
- **Important symbols/configuration:** Builder state includes `typeCache`, constrained-FP flags (`isFPConstrained`, default exception/rounding), and symbol uniquing maps (`recordNames`, `globalsVersioning`). Notable APIs include string/record constant builders, integer-width helpers, load/store wrappers on `Address`, array-decay/index helpers, versioned globals, bitfield ops, vector masked/shuffle ops, class-address ops, and `emitIntrinsicCallOp`.
- **Dependencies:** Pulls in `Address`, record-layout/type-cache support, MLIR builders/attrs, CIR data layout/types/ops, LLVM FP enums, and `MissingFeatures`. Many convenience methods are thin wrappers around CIR dialect ops or cached type objects.
- **Integration role:** This is the core construction surface used throughout CIRGen. It hides repetitive MLIR/CIR op signatures, preserves alignment/address metadata, ensures type canonicalization via `typeCache`, and offers a single place for frontend code to request CIR primitives.
- **Risks / incompleteness:** Many helpers assert NYI features instead of handling them, especially around address spaces, metadata/fast-math/fp constraints, some record features, and integer extension/truncation widths outside common cases. Because so much codegen funnels through this class, any incorrect helper semantics propagate widely.
- **Study notes:** Read this as the “vocabulary” of CIR emission. The implementation file covers only a subset; many inline methods here already expose important policy, especially around constants, record naming, alignment-preserving address transforms, and specialized op construction.
