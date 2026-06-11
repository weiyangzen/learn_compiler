# Research: sources/llvm-project/clang/test/Modules/ModuleDebugInfo.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/ModuleDebugInfo.cpp`
Purpose: compares debug-info emission between Objective-C++ modules and a C++ PCH using `DebugCXX`. Key config: `-debug-info-kind=limited`, `-dwarf-version=5`, `-fmodule-format=obj`, many `FileCheck` patterns on DI nodes. Role: large regression corpus for module debug metadata stability, especially templates, typedefs, anonymous types, and imported entities. Risks/study notes: value is in the expected DWARF/LLVM IR shape, not runtime code.
