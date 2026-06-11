# Research: sources/llvm-project/clang/lib/CIR/Dialect/Transforms/CMakeLists.txt

Source group: `group-004867-cde25a9c8690`
Grouped report: `Docs/researches/groups/group-004867-cde25a9c8690_research.md`

## `sources/llvm-project/clang/lib/CIR/Dialect/Transforms/CMakeLists.txt`
- Builds `MLIRCIRTransforms`, the main CIR transform/pass library, and includes a `TargetLowering` subdirectory.
- Important configuration:
  - Sources include canonicalization, simplification, EH/C++ ABI lowering, CFG flattening, alloca hoisting, lowering prep, goto solving, idiom recognition, and target lowering.
  - Depends on `MLIRCIRPassIncGen`.
  - Public links span Clang AST/basic libraries, MLIR analysis/pass/transform utilities, CIR core/interfaces/target-lowering, and OpenACC/OpenMP dialects.
- Integration role: top-level build definition for CIR’s optimization and lowering pipeline.
- Risks:
  - Broad dependency surface suggests passes here may rely on both frontend semantic info and multiple MLIR dialects; build/link churn is likely when interfaces move.
- Study notes:
  - Use this file as the map of transform-stage components and cross-dialect dependencies for the CIR pipeline.
