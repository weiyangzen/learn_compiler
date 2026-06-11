# Research: sources/llvm-project/clang/test/Templight/templight-exception-spec-func.cpp

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/Templight/templight-exception-spec-func.cpp`
Purpose: verifies Templight emits `ExceptionSpecInstantiation` for `noexcept(B)` on a function template. `f<false>()` should generate substitution, template instantiation, exception-spec instantiation, and a second instantiation sequence. Integration role is tracing of exception-spec-specific work.
