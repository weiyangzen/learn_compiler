# Research: sources/llvm-project/clang/test/CodeGen/available-externally-hidden.cpp

Source group: `group-005753-c2a9a2cb9504`
Grouped report: `Docs/researches/groups/group-005753-c2a9a2cb9504_research.md`

## `sources/llvm-project/clang/test/CodeGen/available-externally-hidden.cpp`
Purpose: regression test that optimized-away `available_externally` functions become declarations with default visibility, not hidden, under `-fvisibility=hidden -O2`. Key symbols are `Filter`, `Sender`, `SyncMessageFilter`, `TestSyncMessageFilter`, and the thunk `_ZThn16_...Send`. Integration is visibility handling during optimization-driven emission suppression; risk is C++ ABI/mangling sensitive.
