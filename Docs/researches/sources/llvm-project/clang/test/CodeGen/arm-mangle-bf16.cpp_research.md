# Research: sources/llvm-project/clang/test/CodeGen/arm-mangle-bf16.cpp

Source group: `group-005739-cf67c06400b0`
Grouped report: `Docs/researches/groups/group-005739-cf67c06400b0_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mangle-bf16.cpp`
Purpose: single-purpose C++ ABI test for `__bf16` mangling. `void foo(__bf16)` must mangle as `_Z3foou6__bf16`, independent of whether `+bf16` is enabled for the target. Risk is tying name mangling to target legality instead of source-level type identity.
