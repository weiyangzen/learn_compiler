# Research: sources/llvm-project/clang/test/SemaCXX/Inputs/warn-new-overaligned-3.h

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/SemaCXX/Inputs/warn-new-overaligned-3.h`
Fake system `<new>` header for over-aligned allocation warnings. It defines ordinary and placement `operator new/new[]` in system-header context so tests can check whether diagnostics are suppressed or redirected appropriately.
