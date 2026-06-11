# Research: sources/llvm-project/clang/test/SemaCXX/Inputs/malloc.h

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/SemaCXX/Inputs/malloc.h`
Minimal fake system `malloc` declaration with the `__malloc__` attribute, wrapped in `extern "C"`. It exists so tests can reason about allocation attributes without depending on libc headers.
