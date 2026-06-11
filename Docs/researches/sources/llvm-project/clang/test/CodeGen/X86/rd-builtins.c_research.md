# Research: sources/llvm-project/clang/test/CodeGen/X86/rd-builtins.c

Source group: `group-005734-b596ec0bd316`
Grouped report: `Docs/researches/groups/group-005734-b596ec0bd316_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/rd-builtins.c`
Purpose: checks timestamp/performance-counter intrinsics `_rdpmc`, `_rdtsc`, and `__rdtscp`. Important detail is `__rdtscp` returning a struct-like `{i64,i32}` intrinsic result that Clang splits into stored AUX value plus returned TSC. Integration role: validates header wrappers that expose mixed return/out-parameter APIs. Risk/study note: `test_rdtsc` returns `int` despite `_rdtsc` producing `i64`; the check intentionally focuses on the intrinsic call, not truncation semantics.
