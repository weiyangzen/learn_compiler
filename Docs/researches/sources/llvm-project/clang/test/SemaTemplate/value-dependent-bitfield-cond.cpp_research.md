# Research: sources/llvm-project/clang/test/SemaTemplate/value-dependent-bitfield-cond.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/value-dependent-bitfield-cond.cpp`
Purpose: confirms a value-dependent bit-field can still be used in a boolean condition without premature diagnostics. `A<b>::c` is the key symbol. Study note: this is a very small dependency-sensitive expression test.
