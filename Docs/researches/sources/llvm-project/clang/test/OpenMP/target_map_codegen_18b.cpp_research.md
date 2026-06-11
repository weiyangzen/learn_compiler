# Research: sources/llvm-project/clang/test/OpenMP/target_map_codegen_18b.cpp

Source group: `group-005926-5ec8da72d45b`
Grouped report: `Docs/researches/groups/group-005926-5ec8da72d45b_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_18b.cpp`
Purpose: second wrapper for the shared explicit-map matrix, still in `USE` mode, covering the remaining `-fopenmp` target/version combinations not handled in `18a.cpp`.

Important symbols/configuration: same include/copy pattern; `USE` and `CK19` defined; `-Wno-vla` retained. RUN lines cover `i386` with OpenMP 4.5 and both targets without version override.

Dependencies/integration role: purely distribution of the shared test matrix over more command lines to reduce timeout/regex pressure.

Risks/study notes: wrapper-only; any behavioral reading must come from the included `.inc`.
