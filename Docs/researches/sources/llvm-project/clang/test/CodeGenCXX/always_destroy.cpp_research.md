# Research: sources/llvm-project/clang/test/CodeGenCXX/always_destroy.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/always_destroy.cpp`
- Purpose: Tests interaction between `-fc++-static-destructors` modes and the `[[clang::always_destroy]]` / `[[clang::no_destroy]]` attributes.
- Key points: ordinary globals/thread-locals may skip destructor registration depending on mode, but `always_destroy` forces `__cxa_atexit` or `_tlv_atexit`; `no_destroy` suppresses both; local statics inside `f()` are also covered. Study note: this file is about destructor registration policy, not object construction.
