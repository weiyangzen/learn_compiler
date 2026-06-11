# Research: sources/llvm-project/clang/test/CodeGenCXX/align-avx-complete-objects.cpp

Source group: `group-005779-f4b4783ba563`
Grouped report: `Docs/researches/groups/group-005779-f4b4783ba563_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/align-avx-complete-objects.cpp`
- Purpose: Tests how overaligned AVX vector complete objects are allocated and accessed under `-fmax-type-align=16`, with different behavior before and after C++17 aligned new.
- Key points: `TestAlign` uses plain `__vector_size__(32)` type and expects ordinary `operator new` pre-C++17 versus aligned `operator new(size_t, align_val_t)` in C++17+; `TestAlign2` uses explicit `aligned(32)` typedef chains and expects 32-byte accesses. Risks/study notes: good example of the distinction between nominal vector width, explicit alignment attributes, and language-version-driven allocation selection.
