# Research: sources/llvm-project/clang/test/CodeCompletion/end-of-ident.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/CodeCompletion/end-of-ident.cpp`
Equivalent token-boundary regression for ordinary identifiers and keywords. At `class cls`, both keyword `class` and type `classifier` should appear at various cursor offsets; after `class ` only `classifier` should remain, proving context-sensitive keyword suppression.
