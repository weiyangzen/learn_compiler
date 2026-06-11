# Research: sources/llvm-project/clang/test/SemaCXX/cxx1y-initializer-aggregates.cpp

Source group: `group-006068-51d1137cd58a`
Grouped report: `Docs/researches/groups/group-006068-51d1137cd58a_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx1y-initializer-aggregates.cpp`
Purpose: tests C++14 aggregate initialization with in-class initializers, unions, constexpr interaction, self-reference via default member initializers, and nested unions/anonymous structs. Important symbols: `in_class_init::A/B/C`, `use_self::FibTree`, `nested_union::Test*`, and `GH112560::U`. Dependencies are aggregate initialization rules after default member initializers were allowed, union active-member tracking, and constexpr evaluation. Integration role: guards newer aggregate semantics and several crash/recovery edges around invalid default initializers. Risk/study note: `FibTree` intentionally demonstrates the limitation that some default member initializers need the full object state and thus become ill-formed during aggregate initialization.
