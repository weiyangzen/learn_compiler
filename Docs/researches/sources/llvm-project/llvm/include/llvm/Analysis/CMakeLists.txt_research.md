# Research: sources/llvm-project/llvm/include/llvm/Analysis/CMakeLists.txt

Source group: `group-006157-66d4ecd9bbca`
Grouped report: `Docs/researches/groups/group-006157-66d4ecd9bbca_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/CMakeLists.txt`
- Purpose: generates public analysis-side tablegen output for target library info.
- Important symbols/config: `LLVM_TARGET_DEFINITIONS TargetLibraryInfo.td`, `tablegen(LLVM TargetLibraryInfo.inc -gen-target-library-info)`, `add_public_tablegen_target(analysis_gen)`.
- Dependencies/integration: build-time dependency between `TargetLibraryInfo.td` and generated `TargetLibraryInfo.inc`; makes generated data available as a public target for the analysis subsystem.
- Risks: very small but central build hook; if tablegen inputs or target wiring break, downstream analysis headers/sources depending on `TargetLibraryInfo.inc` fail.
- Study notes: this is a pure build-generation entry, not runtime logic.
