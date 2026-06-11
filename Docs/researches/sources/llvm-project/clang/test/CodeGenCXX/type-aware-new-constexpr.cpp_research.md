# Research: sources/llvm-project/clang/test/CodeGenCXX/type-aware-new-constexpr.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/type-aware-new-constexpr.cpp`
Checks that typed `operator new/delete` participate correctly in constexpr evaluation and still produce the expected runtime IR when `doSomething()` is emitted as a normal function. The template `Tag<...>` uses the constexpr result to prove compile-time evaluation, while `main()` forces a runtime call. This bridges constant evaluation and typed-allocation codegen.
