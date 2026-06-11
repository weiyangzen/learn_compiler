# Research: sources/llvm-project/clang/test/OpenMP/target_map_codegen_27.cpp

Source group: `group-005927-1be2d702879a`
Grouped report: `Docs/researches/groups/group-005927-1be2d702879a_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_map_codegen_27.cpp`
- Purpose: verifies mapping of pointer references (`int *&`) both as a scalar reference and as an attached array section.
- Important symbols/configuration: `explicit_maps_pointer_references(int *p)`; local alias `int *&a = p`; region 00 `map(a)` and region 01 `map(a[2:100])`; `CK28` prefixes with size/type checks.
- Dependencies: depends on reference lowering in Clang IR, OpenMP pointer attachment semantics, and ABI-dependent pointer sizes.
- Integration role: checks that a C++ reference-to-pointer is treated as a reference to the pointer object, then dereferenced correctly when building target base/pointer entries and section starts.
- Risks: reference lowering and attachment handling are both fragile areas; the checks assume a specific load chain through the reference storage.
- Study notes: region 00 is the minimal “reference to pointer as scalar” case; region 01 adds the more interesting attach pattern where the map base is the pointee base and the attached pointer object remains separately represented.
