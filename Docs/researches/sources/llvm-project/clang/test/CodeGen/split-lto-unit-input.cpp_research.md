# Research: sources/llvm-project/clang/test/CodeGen/split-lto-unit-input.cpp

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/split-lto-unit-input.cpp`
Purpose: verifies that a `-fsplit-lto-unit` bitcode file, when consumed again, retains the regular-LTO side entities needed for C++ RTTI/vtables. Polymorphic `A`/`B` and `use()` force `_ZTI*`, `_ZTS*`, and `_ZTV*` symbols to survive into the emitted object and IR. Risk is the bitcode input pipeline dropping linked LTO material.
