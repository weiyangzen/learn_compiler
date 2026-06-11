# Research: sources/llvm-project/clang/test/AST/ByteCode/spaceship.cpp

Source group: `group-005013-09aa7614c4ef`
Grouped report: `Docs/researches/groups/group-005013-09aa7614c4ef_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/spaceship.cpp`
- Purpose: exercises defaulted three-way comparison (`<=>`) analysis, deletedness, synthesis from `==`/`<`, access control, ambiguity, standard ordering category conversions, and preference for explicit candidates over synthesis. It runs with exceptions enabled because some test helpers throw if synthesis asks the wrong question.
- Important symbols are local `std::strong_ordering` / `weak_ordering` / `partial_ordering`, template wrappers `Deletedness::Cmp` / `CmpArray`, synthesis harness `Synthesis::Cmp`, and cases in `Access` and `Preference`. Integration role is Sema+constexpr coverage for C++20 comparison generation; main risks are defaulted-comparison deletion rules, candidate ranking, and poor diagnostics around `void`-returning comparison operators noted inline as FIXME.
