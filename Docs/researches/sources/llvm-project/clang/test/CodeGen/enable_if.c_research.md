# Research: sources/llvm-project/clang/test/CodeGen/enable_if.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/enable_if.c`
Purpose: verifies overload resolution/codegen picks the correct `overloadable`/`enable_if` candidate when taking function addresses or calling ambiguous overload sets. Symbols `foo`, `bar`, `baz`, `qux`, local `foo` in `test5`; integration role is mangling plus overload ranking, with a notable risk around secondary attributes like `pass_object_size`.
