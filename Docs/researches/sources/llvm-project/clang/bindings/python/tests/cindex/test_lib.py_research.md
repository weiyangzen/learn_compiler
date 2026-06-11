# Research: sources/llvm-project/clang/bindings/python/tests/cindex/test_lib.py

Source group: `group-004759-36a8b289af76`
Grouped report: `Docs/researches/groups/group-004759-36a8b289af76_research.md`

## `sources/llvm-project/clang/bindings/python/tests/cindex/test_lib.py`
Purpose: statically verifies that every `clang_*` function invoked in `clang.cindex` is present in `FUNCTION_LIST`. Important symbols are Python `ast` parsing and `clang.cindex.FUNCTION_LIST`. Integration role: protects the registration table from omissions that would yield runtime ABI failures. Risks/study notes: it only catches direct call spellings present in the Python AST; dynamically constructed or indirect accesses would not be covered.
