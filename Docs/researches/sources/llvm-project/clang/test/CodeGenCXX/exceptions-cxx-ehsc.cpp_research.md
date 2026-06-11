# Research: sources/llvm-project/clang/test/CodeGenCXX/exceptions-cxx-ehsc.cpp

Source group: `group-005786-b89c537bfddc`
Grouped report: `Docs/researches/groups/group-005786-b89c537bfddc_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/exceptions-cxx-ehsc.cpp`

- Purpose: tests Windows `/EHsc`-style behavior around whether calls are emitted as `call` or `invoke` depending on noexcept assumptions and dynamic exception specs.
- Important symbols/config: `test1::never_throws()` as `extern "C"` under `-fexternc-nounwind`, and `test2::throws_int() throw(int)`.
- Dependencies/integration: covers MSVC-style EH lowering decisions for normal calls inside cleanup scopes.
- Risks/study notes: the distinction is call-site unwindability, not catching behavior. Very useful for seeing how Clang models `extern "C"` nounwind assumptions.
