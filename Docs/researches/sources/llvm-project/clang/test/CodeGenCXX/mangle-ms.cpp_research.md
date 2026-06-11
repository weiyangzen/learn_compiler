# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-ms.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms.cpp`
Purpose: baseline MS ABI smoke suite spanning namespaces, anonymous namespaces, statics, operators, arrays, function pointers, blocks, entrypoints, overloaded new/delete, pass-object-size attributes, `_Atomic`, `_Complex`, `_Float16`, inline locals with unnamed types, and many linkage/calling-convention cases. Important symbols include `foo`, `bar`, `alpha`, `beta`, `extern_c_func`, `OverloadedNewDelete`, `TypedefNewDelete`, `PassObjectSize::*`, and `Atomic::f`. Integration role: catch-all regression bed for core MS mangling plus Clang extensions. Risk: breadth is the main issue; failures need to be localized by comment block.
