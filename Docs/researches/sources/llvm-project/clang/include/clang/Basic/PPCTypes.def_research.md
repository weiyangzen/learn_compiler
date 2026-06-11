# Research: sources/llvm-project/clang/include/clang/Basic/PPCTypes.def

Source group: `group-004792-9dcd89835d6b`
Grouped report: `Docs/researches/groups/group-004792-9dcd89835d6b_research.md`

## `sources/llvm-project/clang/include/clang/Basic/PPCTypes.def`
- X-macro list of PowerPC-specific vector/MMA/VSX builtin types.
- Important content:
  - Supports `PPC_VECTOR_TYPE`, `PPC_VECTOR_MMA_TYPE`, and `PPC_VECTOR_VSX_TYPE`.
  - Listed types: `__dmr2048`, `__dmr1024`, `__vector_quad`, `__vector_pair`.
- Dependencies/configuration:
  - Macro fallbacks let includers request all types, only MMA types, or only VSX types.
- Integration role:
  - Centralizes PPC builtin type definitions for type system/codegen tables.
- Risks:
  - Data-only macro file; consumer macro choices determine what subsets get emitted.
- Study notes:
  - Type sizes are explicit in bits and likely feed builtin type metadata.
