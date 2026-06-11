# Research: sources/llvm-project/clang/test/PCH/Inputs/std-compare.h

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/Inputs/std-compare.h`
Purpose: hand-rolled `<compare>` subset used to exercise C++20 three-way comparison through PCH. Important symbols are `partial_ordering`, `weak_ordering`, `strong_ordering`, helper enums, `_CmpUnspecifiedParam`, numerous friend comparison operators, and `<=>` overloads. Dependencies/integration: constexpr evaluation, overloaded operators, inline variables, and comparison-category conversions. Risk/study note: large semantic surface in a local header avoids depending on libc++, but it means the test assumes this simplified model exactly.
