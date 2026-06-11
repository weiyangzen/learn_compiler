# Research: sources/llvm-project/clang/test/CodeGen/builtin-expect-with-probability.cpp

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin-expect-with-probability.cpp`
Purpose: tests optimized lowering of `__builtin_expect_with_probability` to `llvm.expect.with.probability` in C++. `expect_taken`, `expect_not_taken`, templated `expect_taken_template`, side-effecting expected values, and switch conditions all ensure the intrinsic is only emitted at `-O1` and preserves side effects. Integration role: provides branch-probability metadata plumbing from source builtin to IR intrinsic. Risk/study note: both the compared value and expected value may have runtime computation, and that evaluation must remain intact.
