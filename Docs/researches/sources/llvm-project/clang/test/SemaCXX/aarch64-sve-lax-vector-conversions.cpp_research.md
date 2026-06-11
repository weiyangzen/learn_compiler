# Research: sources/llvm-project/clang/test/SemaCXX/aarch64-sve-lax-vector-conversions.cpp

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/SemaCXX/aarch64-sve-lax-vector-conversions.cpp`
Checks how `-flax-vector-conversions={none,integer,all}` affects implicit conversions between fixed-size GNU/SVE vectors and scalable SVE types. The functions separate integer-only permissive cases from full floating cases; study note: `svbool_t` remains special and intentionally incompatible across these modes.
