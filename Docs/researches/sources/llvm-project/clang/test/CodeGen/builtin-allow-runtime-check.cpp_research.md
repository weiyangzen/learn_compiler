# Research: sources/llvm-project/clang/test/CodeGen/builtin-allow-runtime-check.cpp

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtin-allow-runtime-check.cpp`
Purpose: checks lowering of `__builtin_allow_runtime_check` to `llvm.allow.runtime.check(metadata !"mycheck")`. `test` and `test_twice` ensure each source invocation becomes a separate intrinsic call and ordinary boolean composition happens around the results. Integration role: protects a newer builtin-to-intrinsic mapping. Risk/study note: repeated identical strings are not CSE’d here.
