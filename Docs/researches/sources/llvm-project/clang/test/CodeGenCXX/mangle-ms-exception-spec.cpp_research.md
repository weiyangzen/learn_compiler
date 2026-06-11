# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-exception-spec.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-exception-spec.cpp`
Purpose: tests MS ABI behavior for `noexcept` in function types across language modes and compatibility settings. `a`/`c` should only change under C++17 compatibility, while ordinary `nochange()` and `d(int())` do not; class templates `e<T(U...) noexcept>` and `f<T(U...)>` extend the check into virtual methods. Integration role: locks the boundary where `noexcept` becomes part of type mangling. Risk: easy to over-apply to all noexcept functions instead of only noexcept function types.
