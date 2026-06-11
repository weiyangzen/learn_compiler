# Research: sources/llvm-project/clang/test/CodeCompletion/accessibility-crash.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/accessibility-crash.cpp`
Crash test for lambda-local completion of inherited inaccessible members. Inside `Y` deriving from `X`, the completion list must include `pub`, `prot`, and inaccessible `priv` with correct tags, proving access checks and base-member enumeration do not crash in nested lambda contexts.
