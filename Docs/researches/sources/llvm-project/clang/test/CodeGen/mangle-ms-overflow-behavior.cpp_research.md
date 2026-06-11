# Research: sources/llvm-project/clang/test/CodeGen/mangle-ms-overflow-behavior.cpp

Source group: `group-005769-b7acb3fbb030`
Grouped report: `Docs/researches/groups/group-005769-b7acb3fbb030_research.md`

## `sources/llvm-project/clang/test/CodeGen/mangle-ms-overflow-behavior.cpp`
Purpose: checks MSVC-style mangling for overflow-behavior-qualified integer types under `-fexperimental-overflow-behavior-types`. Important symbols are the typedef `int_wrap`, attributes `overflow_behavior(wrap|trap)`, and the expected mangled names referencing `ObtWrap_` / `ObtTrap_` templates in `__clang`. Integration role: it ties a Clang extension type attribute into Microsoft ABI mangling. Study note: the file is tiny but important because name mangling is the external contract.
