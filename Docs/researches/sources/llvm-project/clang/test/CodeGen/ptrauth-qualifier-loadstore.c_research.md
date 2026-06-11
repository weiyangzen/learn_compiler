# Research: sources/llvm-project/clang/test/CodeGen/ptrauth-qualifier-loadstore.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/ptrauth-qualifier-loadstore.c`
Purpose: exhaustive load/store/resign/auth matrix for `__ptrauth`-qualified data pointers and function pointers, with and without address discrimination, same/different discriminators, and calls through converted values. Important symbols are qualifier macros (`IQ`, `AQ`, `DIFF_*`, `ZERO_*`), globals `global_upi`/`global_iqpi`/`global_aqpi` and function-pointer analogues, `use_upi`, `use_upf`, plus many `test_store_*` and `test_load_*` functions. Integration role: this is the operational semantics test for reading, writing, converting, and using qualified pointers in ordinary code; risk is extremely high because every path depends on exact auth/resign policy and null-branch shaping.
