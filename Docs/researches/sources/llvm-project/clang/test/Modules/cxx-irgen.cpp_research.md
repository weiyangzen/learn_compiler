# Research: sources/llvm-project/clang/test/Modules/cxx-irgen.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/cxx-irgen.cpp`
Purpose: large IR-generation regression using imported module templates/classes. Key checks: inline method emission, available_externally/alwaysinline functions, implicit special members, operator delete lookup, template calls. Role: validates IRGen after deserializing rich C++ AST from modules. Risk: highly target/IR-shape specific.
