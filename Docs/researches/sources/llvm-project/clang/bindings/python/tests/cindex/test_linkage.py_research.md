# Research: sources/llvm-project/clang/bindings/python/tests/cindex/test_linkage.py

Source group: `group-004759-36a8b289af76`
Grouped report: `Docs/researches/groups/group-004759-36a8b289af76_research.md`

## `sources/llvm-project/clang/bindings/python/tests/cindex/test_linkage.py`
Purpose: checks `Cursor.linkage` for no-linkage, internal, unique-external, and external cases in C++. Important symbols are `LinkageKind` and helper cursor lookup. Integration role: validates `clang_getCursorLinkage` mapping. Risks/study notes: anonymous-namespace behavior is specifically used to produce `UNIQUE_EXTERNAL`.
