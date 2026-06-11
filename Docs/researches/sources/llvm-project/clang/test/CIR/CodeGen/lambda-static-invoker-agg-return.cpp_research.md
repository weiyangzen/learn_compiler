# Research: sources/llvm-project/clang/test/CIR/CodeGen/lambda-static-invoker-agg-return.cpp

Source group: `group-005059-cbbde0b53228`
Grouped report: `Docs/researches/groups/group-005059-cbbde0b53228_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/lambda-static-invoker-agg-return.cpp`
- Purpose: validates the static invoker generated for unary `+` conversion of a captureless lambda when `operator()` returns an aggregate.
- Important symbols/configuration: `struct S`, `make_s`, `agg_invoker`; CIR expects a private `__invoke` that allocates an unused capture object and returns `!rec_S` directly, while OGCG still uses `sret`.
- Dependencies/integration: covers ABI-sensitive differences between CIR/LLVM aggregate returns and direct OGCG lowering for function-pointer-compatible lambda invokers.
- Risks/study notes: this is a focused regression guard for avoiding extra temporary aggregate copies in the CIR path.
