# Research: sources/llvm-project/clang/bindings/python/tests/cindex/util.py

Source group: `group-004760-7a0e00415517`
Grouped report: `Docs/researches/groups/group-004760-7a0e00415517_research.md`

## `sources/llvm-project/clang/bindings/python/tests/cindex/util.py`
Shared test helpers for constructing in-memory translation units and searching cursors by spelling. `get_tu()` chooses default filenames/flags by language and feeds `unsaved_files` into `TranslationUnit.from_source`; `get_cursor()` and `get_cursors()` do preorder traversal over `Cursor`/`TranslationUnit`. Integration role is reducing boilerplate across Python binding tests; main risk is the mutable default `flags=[]`, even though the function currently copies it before mutation.
