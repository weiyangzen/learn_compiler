# Research: sources/llvm-project/clang/test/CIR/CodeGenCXX/sizeof-pack.cpp

Source group: `group-005069-63d99f4b9c6a`
Grouped report: `Docs/researches/groups/group-005069-63d99f4b9c6a_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGenCXX/sizeof-pack.cpp`
Purpose: verifies `sizeof...(Ts)` handling in template instantiations, including both empty and non-empty packs, and how pack expansion in an array initializer becomes a private constant global copied into a stack array. Important symbols are `foo`, the `values[sizeof...(Ts)+1]` local, the generated `@__const._Z3foo...values` globals, and return values `0` or `3`; dependencies are template instantiation, constant array formation, and memcpy-based local initialization. Integration role: ensures CIR constant-folds pack size and expansion results into stable data rather than synthesizing loops; risk/study note: the empty-pack case is important because classic codegen uses memset there while CIR still routes through a constant global copy.
