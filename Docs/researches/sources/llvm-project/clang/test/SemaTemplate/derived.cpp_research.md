# Research: sources/llvm-project/clang/test/SemaTemplate/derived.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/derived.cpp`
Purpose: tests deduction and conversion behavior through template-derived classes plus several instantiation-time incomplete-type failures. Key symbols are `vector`/`vector2`, `Foo`/`Foo2`, and regression namespaces `rdar13267210`, `PR16292`, `rdar14183893`; integration is overload deduction and class instantiation, with risk in base conversion visibility and delayed completeness checks.
