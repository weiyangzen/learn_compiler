# Research: sources/llvm-project/clang/test/SemaCXX/type-trait-synthesizes-from-spaceship.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/type-trait-synthesizes-from-spaceship.cpp`
Purpose: tests new builtins that detect whether relational operators are synthesized from `<=>`. Important symbols: builtins `__builtin_lt/le/gt/ge_synthesizes_from_spaceship`, local `std::strong_ordering`, and many type patterns (`DefaultSpaceship`, `CustomLT*`, `Custom*AndSpaceship`, `DifferentTypes`, `DefaultedCmpAndSpaceship`). Dependencies/integration: C++20 comparison machinery plus Clang builtin introspection. Risks/study notes: this is a semantic-policy test; TODO comments show current intentionally imperfect behavior around defaulted comparison operators and primitive `int`.
