# Research: sources/llvm-project/clang/test/SemaTemplate/instantiate-member-expr.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/instantiate-member-expr.cpp`
Purpose: covers template instantiation of member expressions including dependent base ambiguity, member calls through qualified template-ids, and invalid non-static data member references. Key symbols are `ExprEngine::registerCheck`, `test1::B`, `test2::B`, and `PR14124::*`; integration is member lookup and base-class selection during instantiation.
