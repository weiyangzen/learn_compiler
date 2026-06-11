# Research: sources/llvm-project/clang/test/SemaTemplate/generic-lambda.cpp

Source group: `group-006094-6a74ef2acbdf`
Grouped report: `Docs/researches/groups/group-006094-6a74ef2acbdf_research.md`

## `sources/llvm-project/clang/test/SemaTemplate/generic-lambda.cpp`
Purpose: positive C++20 test for nested generic lambdas, template parameter capture across nested scopes, concepts in lambda templates, and dependent `noexcept` in lambda bodies. Key symbols are `t1`, disabled `t2`/`t3`, and `GH95735::foo`; integration is local template-depth bookkeeping and lambda exception-spec handling, with risk in depth collisions and dependent-noexcept value dependence.
