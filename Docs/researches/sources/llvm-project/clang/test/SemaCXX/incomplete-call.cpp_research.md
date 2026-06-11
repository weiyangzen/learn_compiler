# Research: sources/llvm-project/clang/test/SemaCXX/incomplete-call.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/incomplete-call.cpp`
Purpose: ensures calling functions/operators returning incomplete types is rejected across all call syntaxes, including member calls, operator overloads, pointers-to-members, function pointers, and template instantiations. Symbols/config: incomplete `A`, function `f`, template `ft`, class `B` with many operators, incomplete `C`, and `pr18542::X::basic_istream`. Dependencies/integration: semantic coverage for incomplete return type checks plus one nested-class out-of-line-definition mismatch case. Risks/study: the file cleanly enumerates which syntactic forms eventually funnel into the same “calling … with incomplete return type” rule.
