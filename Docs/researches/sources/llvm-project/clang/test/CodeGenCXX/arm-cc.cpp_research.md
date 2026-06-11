# Research: sources/llvm-project/clang/test/CodeGenCXX/arm-cc.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/arm-cc.cpp`
- Purpose: Verifies ARM AAPCS lowering for nontrivial class parameters and return values.
- Key points: `foo(void*)` returning `SMLoc` uses `sret`, while `zed(SMLoc)` takes the class with `dead_on_return`; callers `bar` and `baz` exercise both. Study note: useful as a compact ABI reference for small nontrivial C++ objects on 32-bit ARM.
