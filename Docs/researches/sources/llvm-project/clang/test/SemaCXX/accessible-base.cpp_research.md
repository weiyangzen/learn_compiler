# Research: sources/llvm-project/clang/test/SemaCXX/accessible-base.cpp

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/SemaCXX/accessible-base.cpp`
Covers ambiguous direct-base accessibility diagnostics and Microsoft compatibility mode behavior. `Y2`, `Z1`, and `Z2` intentionally create duplicate `A` subobjects; standard mode errors on conversion, while MS mode warns as an extension.
