# Research: sources/llvm-project/clang/test/SemaCXX/cxx23-builtin-subscript.cpp

Source group: `group-006069-2f5f4099b636`
Grouped report: `Docs/researches/groups/group-006069-2f5f4099b636_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx23-builtin-subscript.cpp`
Purpose: validates C++23 multi-argument subscript parsing/diagnostics for built-in types, vectors, matrices, enums, and MS `__declspec(property)` subscripts. Important symbols are `vec3`, `mat3`, `Prop::two/three`, and many bad forms like `p[1,2]` that should diagnose “expects exactly one argument.” Integration role is parser/Sema distinction between built-in, matrix, and property subscripting; risk is accidentally treating comma expressions as valid indices.
