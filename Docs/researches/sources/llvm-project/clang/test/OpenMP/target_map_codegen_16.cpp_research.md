# Research: sources/llvm-project/clang/test/OpenMP/target_map_codegen_16.cpp

Source group: `group-005926-5ec8da72d45b`
Grouped report: `Docs/researches/groups/group-005926-5ec8da72d45b_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_16.cpp`
Purpose: checks implicit mapping of a plain aggregate/class object captured by value into a target region.

Important symbols/configuration: class `SSS { int a; double b; }`; function `implicit_maps_struct`. `CK17` asserts the struct LLVM type, region ID symbol, a two-element size/type table, and a kernel that receives a single pointer to the struct object.

Dependencies/integration role: regression coverage for whole-struct map lowering, verifying that Clang maps the aggregate as a single `TOFROM | TARGET_PARAM | IMPLICIT` entry rather than decomposing it into members.

Risks/study notes: fragile to ABI/layout changes because the checked size is `16|12` depending on target. Good reference for contrasting whole-object implicit mapping with the member-splitting behavior in `target_map_codegen_14.cpp`.
