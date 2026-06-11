# Research: sources/llvm-project/clang/test/PCH/pragma-redefine-extname.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/pragma-redefine-extname.c`
Purpose: tests that `#pragma redefine_extname` entries from a header PCH affect later function definitions and do so deterministically. The source defines `undecfunc2()` calling `undecfunc1()` and checks the emitted symbol names, while also ensuring a `static` function gets a warning because the pragma only applies to external C declarations. Risk is dropping pragma mappings or non-deterministic serialization order.
