# Research: sources/llvm-project/clang/test/OpenMP/target_map_codegen_21.cpp

Source group: `group-005926-5ec8da72d45b`
Grouped report: `Docs/researches/groups/group-005926-5ec8da72d45b_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_21.cpp`
Purpose: regression coverage for explicit mapping of globals: plain globals, arrays, pointers, structs, arrays of structs, pointer-to-struct, and templated struct globals.

Important symbols/configuration: globals `a`, `c`, `d`, `sa`, `sc`, `sd`, `sta`, `stc`, `std`; structs `ST` and `template<typename T> STT`. `explicit_maps_globals()` contains 15 numbered regions. `CK22` checks exact descriptor tables and attach patterns for pointer globals such as `d[2:5]`, `sd[2:5]`, and `std[2:5]`.

Dependencies/integration role: complements local/argument tests by verifying that global symbols map directly via global addresses and that section GEPs are formed from those globals without capture structs.

Risks/study notes: this file is a strong reference for global-address lowering. The main risk is brittleness to pointer section lowering and ABI layout of templated/global structs.
