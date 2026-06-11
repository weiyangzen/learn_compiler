# Research: sources/llvm-project/clang/test/Modules/overloadable-attrs.cpp

Source group: `group-005840-918161e66a14`
Grouped report: `Docs/researches/groups/group-005840-918161e66a14_research.md`

## `sources/llvm-project/clang/test/Modules/overloadable-attrs.cpp`
Purpose: verifies that declarations differing only by overload-permitted attributes are not incorrectly merged across modules. Important symbols are the static assertions on `enable_if_attrs::*` and `pass_object_size_attrs::*`, with all declarations coming from `Inputs/overloadable-attrs/a.h` via a module map. Integration role is a no-diagnostics regression for attribute-aware overload sets; risk is accidental canonicalization of attr-bearing decls during module import.
