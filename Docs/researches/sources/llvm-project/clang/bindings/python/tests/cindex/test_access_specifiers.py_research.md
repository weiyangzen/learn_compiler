# Research: sources/llvm-project/clang/bindings/python/tests/cindex/test_access_specifiers.py

Source group: `group-004759-36a8b289af76`
Grouped report: `Docs/researches/groups/group-004759-36a8b289af76_research.md`

## `sources/llvm-project/clang/bindings/python/tests/cindex/test_access_specifiers.py`
Purpose: verifies `Cursor.access_specifier` mapping for C++ class members. Important symbols are `AccessSpecifier`, `get_tu`, and `get_cursor`; dependencies are the binding’s C++ parsing and helper utilities. Integration role: targeted coverage for `clang_getCXXAccessSpecifier` exposure through `Cursor`. Risks/study notes: confirms class cursors return `INVALID`, so callers should not assume only member cursors use the enum.
