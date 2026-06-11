# Research: sources/llvm-project/clang/lib/CIR/Dialect/OpenACC/CMakeLists.txt

Source group: `group-004867-cde25a9c8690`
Grouped report: `Docs/researches/groups/group-004867-cde25a9c8690_research.md`

## `sources/llvm-project/clang/lib/CIR/Dialect/OpenACC/CMakeLists.txt`
- Builds `CIROpenACCSupport` from `CIROpenACCTypeInterfaces.cpp` and `RegisterOpenACCExtensions.cpp`.
- Important configuration:
  - Depends on `MLIRCIRTypeConstraintsIncGen`.
  - Links against `MLIRIR`, `MLIRCIR`, and `MLIROpenACCDialect`.
- Integration role: packages CIR’s OpenACC extension layer separately from core CIR IR.
- Risks:
  - Small library with tight dependency on both CIR core and MLIR OpenACC dialect registration order.
- Study notes:
  - This file shows OpenACC support is implemented as an extension library, not embedded into `MLIRCIR`.
