# Research: sources/llvm-project/clang/test/SemaOpenACC/parallel-assoc-stmt-inst.cpp

Source group: `group-006090-fd24929bb608`
Grouped report: `Docs/researches/groups/group-006090-fd24929bb608_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/parallel-assoc-stmt-inst.cpp`
Small template-instantiation regression for associated statements of `parallel`, `serial`, and `kernels`. `Func<T>` places dependent declarations immediately under each construct; `Func<S>()` is valid, while `Func<int>()` intentionally fails during instantiation with errors at the associated-statement locations (`#ILOC`, `#ILOCSERIAL`, `#ILOCKERNELS`). This ensures OpenACC associated statements participate correctly in delayed template instantiation and error attribution.
