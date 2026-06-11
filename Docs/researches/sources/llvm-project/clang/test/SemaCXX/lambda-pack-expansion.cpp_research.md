# Research: sources/llvm-project/clang/test/SemaCXX/lambda-pack-expansion.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/lambda-pack-expansion.cpp`
- `Purpose / integration`: Sema regression test for C++20 lambda pack expansions across captures, template parameter lists, fold-like comma expansions, and nested lambdas. It exercises parser + semantic propagation of “contains unexpanded parameter pack” state.
- `Key points`: `GH49266` checks copy-vs-ref capture of pack-expanded init-captures with deleted copy ctor `X`; `GH48937` distinguishes valid expansion in `f` from invalid non-pack / unexpanded-pack cases in `g` and `h`; `GH63677`, `GH61460`, and `GH112352` stress nested generic lambdas, forwarded captures, and propagation of pack-ness through local vars / template-template params. Main risk is stale pack-tracking in nested closure scopes.
