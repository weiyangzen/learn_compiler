# Research: sources/llvm-project/clang/test/CodeGenCXX/fp16-overload.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/fp16-overload.cpp`
- Purpose: verifies overload resolution/codegen prefers `foo(float)` over `foo(double)` when passing a `__fp16`.
- Important symbols/config: global `__fp16 a;`, overloaded `foo(float)` / `foo(double)`, `bar()` calling `foo(a)`.
- Dependencies/integration: ARM Linux codegen; `CHECK` asserts only `_Z3foof` is emitted/called.
- Risks/study notes: small semantic regression test tying overload resolution to emitted call target.
