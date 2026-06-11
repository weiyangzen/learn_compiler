# Research: sources/llvm-project/clang/test/CodeGenCXX/rtti-visibility.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/rtti-visibility.cpp`
Checks that class visibility propagates to RTTI: hidden types yield hidden `_ZTI*`/`_ZTS*`, while ordinary weak types remain `linkonce_odr` without hidden visibility. It is a concise policy test for user visibility annotations affecting emitted type metadata.
