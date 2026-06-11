# Research: sources/llvm-project/clang/test/CIR/CodeGen/lambda-dtor-field.cpp

Source group: `group-005059-cbbde0b53228`
Grouped report: `Docs/researches/groups/group-005059-cbbde0b53228_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/lambda-dtor-field.cpp`
- Purpose: checks destructor emission and EH cleanup ordering for lambdas that capture non-trivial objects.
- Important symbols/configuration: `struct S` with constructors/destructor; tests `capture_one`, `capture_two`, `capture_mixed`, `capture_local`, and `stmt_expr_return`; CIR explicitly models `cir.cleanup.scope` and active-flag guarded cleanup.
- Dependencies/integration: ties lambda field construction to closure destructor generation (`D1`/`D2`) and exception unwinding; compares CIR cleanups with LLVM `invoke`/`landingpad` structure and OGCG destructor emission order.
- Risks/study notes: the hardest case is `stmt_expr_return`, where a GNU statement expression can early-return during init-capture; correctness depends on deactivating only the cleanups that should be skipped on normal fallthrough.
