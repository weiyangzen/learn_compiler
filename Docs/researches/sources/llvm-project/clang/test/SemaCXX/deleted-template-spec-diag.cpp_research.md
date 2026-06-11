# Research: sources/llvm-project/clang/test/SemaCXX/deleted-template-spec-diag.cpp

Source group: `group-006071-97f307cbe60b`
Grouped report: `Docs/researches/groups/group-006071-97f307cbe60b_research.md`

## `sources/llvm-project/clang/test/SemaCXX/deleted-template-spec-diag.cpp`
Purpose: regression for diagnostic wording on explicitly deleted function template specializations. Symbols are `fred(const T&)` and deleted specialization `fred(const double&)`. Integration role: narrow fix for reporting “explicitly deleted” rather than “implicitly deleted”; risk is diagnostic regression only.
