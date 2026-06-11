# Research: sources/llvm-project/clang/test/Sema/test-wunaligned-access.cpp

Source group: `group-006057-871369dad0fa`
Grouped report: `Docs/researches/groups/group-006057-871369dad0fa_research.md`

## `sources/llvm-project/clang/test/Sema/test-wunaligned-access.cpp`
- Purpose: C++ variant of unaligned-access warning coverage, with a smaller matrix focused on class-name syntax and nested aggregate cases.
- Important symbols/configuration: `T1..T3`, `U1..U24`, `A1..A9`; distinguishes packed-packed, packed-unpacked, pragma-packed, and nested-aggregate scenarios.
- Dependencies/integration: same ARMv7 + `-emit-llvm` setup as the C test.
- Risks/study notes: useful to compare with the C version to see which cases depend on language syntax vs shared record-layout logic.
