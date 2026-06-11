# Research: sources/llvm-project/clang/test/CodeGen/ubsan-type-ignorelist.cpp

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/ubsan-type-ignorelist.cpp`
Purpose: verifies type-based ignorelisting for UBSan `vptr` downcast checks. `Bar`, `Foo`, global `bar`, and `checkme` are the only visible pieces; risk is matching ignorelist entries against the wrong mangled typeinfo symbol.
