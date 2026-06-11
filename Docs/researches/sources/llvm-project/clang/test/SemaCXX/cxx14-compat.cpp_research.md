# Research: sources/llvm-project/clang/test/SemaCXX/cxx14-compat.cpp

Source group: `group-006068-51d1137cd58a`
Grouped report: `Docs/researches/groups/group-006068-51d1137cd58a_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx14-compat.cpp`
Purpose: compatibility warnings for features newer than C++14 when compiling in later modes with `-Wc++14-compat-pedantic`. Important symbols: fold expressions, namespace/enum attributes, CTAD via `X x`, and dependent cases in `f/g/h`. Dependencies are dialect compatibility warning logic rather than core semantics. Integration role: keeps warning coverage accurate when C++17 constructs appear in source that should be flagged as pre-C++17 incompatible. Study note: `Y<X> yx` is a deliberate non-CTAD control case.
