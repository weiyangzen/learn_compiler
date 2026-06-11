# Research: sources/llvm-project/clang/test/CodeGen/ppc64-float-abi-attr.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/ppc64-float-abi-attr.c`
Purpose: verifies emission of the `float-abi` module flag on PowerPC64 depending on long-double mode. Important symbols are optional `foo(long double, long double)` and `bar`; dependencies are `-mabi=ieeelongdouble`, `-mlong-double-64`, and preprocessor `NOLDBL`. Integration role: protects module-level ABI metadata required by downstream tools; risk is low but tied to target option semantics.
