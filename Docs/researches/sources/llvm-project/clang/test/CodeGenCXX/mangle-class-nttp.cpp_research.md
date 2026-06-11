# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-class-nttp.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-class-nttp.cpp`
- Purpose: exhaustive C++20 mangling suite for class non-type template parameters, including pointers/references/subobjects/member pointers/unions/vectors/bit-fields/floats/bases/arrays/cv-qualifiers/template parameter objects.
- Important symbols/config: types `A`..`M`, many `template void f<...>()` instantiations, plus MSABI comparison checks.
- Dependencies/integration: Linux and Windows C++20 codegen; purely mangling-focused.
- Risks/study notes: one of the richest ABI reference files in this group; best used as a catalog for how structural NTTP values are serialized into mangled names.
