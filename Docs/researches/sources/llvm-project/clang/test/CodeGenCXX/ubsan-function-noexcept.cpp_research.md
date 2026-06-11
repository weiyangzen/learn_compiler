# Research: sources/llvm-project/clang/test/CodeGenCXX/ubsan-function-noexcept.cpp

Source group: `group-005796-cf5e6752faae`
Grouped report: `Docs/researches/groups/group-005796-cf5e6752faae_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ubsan-function-noexcept.cpp`
Purpose: verify function sanitizer type hashing ignores `noexcept` in function identity metadata. `f` and `f_noexcept` must share the same `!func_sanitize` node; `g(void (*)() noexcept)` checks the runtime hash comparisons before indirect call. Integration role is ABI-stable function type checking; risk is treating exception specifications as distinct sanitizer types.
