# Research: sources/llvm-project/clang/test/CodeGenCXX/rtti-layout.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/rtti-layout.cpp`
Runtime-style validation of Itanium RTTI object layout by casting `type_info` to ABI structs and checking vtable kinds, base counts, base offsets/flags, incomplete-type flags, and pointee qualifier stripping through arrays. It depends on exact ABI struct layout and is a high-value study file for how class, SI, VMI, pointer, and member-pointer RTTI are physically represented.
