# Research: sources/llvm-project/clang/lib/CIR/Dialect/OpenMP/CMakeLists.txt

Source group: `group-004867-cde25a9c8690`
Grouped report: `Docs/researches/groups/group-004867-cde25a9c8690_research.md`

## `sources/llvm-project/clang/lib/CIR/Dialect/OpenMP/CMakeLists.txt`
- Builds `CIROpenMPSupport` from `RegisterOpenMPExtensions.cpp`.
- Important configuration:
  - Depends on `MLIRCIROpsIncGen`.
  - Links `MLIRIR`, `MLIRCIR`, and `MLIROpenMPDialect`.
- Integration role: packages CIR’s OpenMP extension wiring as a separate support library.
- Risks:
  - Extension-only library; functionality is absent unless linked and registered.
- Study notes:
  - Unlike OpenACC support, this slice only shows registration, not a separate implementation file for additional models.
