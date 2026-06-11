# Research: sources/llvm-project/clang/test/Preprocessor/header-shadowing.c

Source group: `group-006023-feef051617d2`
Grouped report: `Docs/researches/groups/group-006023-feef051617d2_research.md`

## `sources/llvm-project/clang/test/Preprocessor/header-shadowing.c`
Purpose: tests `-Wshadow-header` diagnostics for duplicate headers, with exceptions for system headers and `#include_next`, plus MSVC-compat one-time behavior. Important symbols/configuration: split-file fixture with `include1/include2/system1/system2`, and separate MS-compat fixture `foo/t1.h -> bar/t2.h -> t3.h`. Dependencies: header search candidate enumeration and warning suppression rules. Integration role: user-facing include hygiene diagnostic. Risks: search-order logic and “warn once” behavior are easy to regress. Study notes: the included `#warning` lines act as ground truth for which file won.
