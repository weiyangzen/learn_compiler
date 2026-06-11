# Research: sources/llvm-project/clang/test/SemaCXX/Inputs/enum-constexpr-conversion-system-header.h

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/SemaCXX/Inputs/enum-constexpr-conversion-system-header.h`
System-header fixture for `-Wenum-constexpr-conversion`: it defines `SystemEnum`, a function that performs both constexpr and non-constexpr out-of-range casts, and a macro doing the same. Integration role is checking when a system-header-originating issue still becomes a user-visible error.
