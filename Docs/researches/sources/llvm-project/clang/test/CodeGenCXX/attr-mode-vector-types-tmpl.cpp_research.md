# Research: sources/llvm-project/clang/test/CodeGenCXX/attr-mode-vector-types-tmpl.cpp

Source group: `group-005780-b375d46c8798`
Grouped report: `Docs/researches/groups/group-005780-b375d46c8798_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/attr-mode-vector-types-tmpl.cpp`
- Purpose: validates `mode(...)` interactions with templates for scalar integers, integer vectors, float vectors, and instantiation using moded typedefs/enums.
- Important symbols/config: `CheckIntScalarTypes`, `CheckIntVectorTypes`, `CheckFloatVectorTypes`, and `CheckInstantiationWithModedType` confirm that template substitution preserves the lowered LLVM storage type (`i8`, `<8 x i16>`, etc.).
- Dependencies/integration: covers GNU mode attributes, vector_size, enum underlying mode, and template mangling/instantiation.
- Risks: only alloca types are checked, so semantic issues beyond layout/type lowering would escape. Good study note: moded typedefs remain semantically distinct in mangling but lower to the target-sized scalar/vector IR types.
