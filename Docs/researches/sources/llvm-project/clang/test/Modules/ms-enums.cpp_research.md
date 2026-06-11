# Research: sources/llvm-project/clang/test/Modules/ms-enums.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/ms-enums.cpp`
Purpose/role: verifies imported visibility rules for MS-style forward enums under modules. Important symbols/configuration: Windows triple with `-fms-extensions -fms-compatibility`, includes `B.h`, and uses `fwd_enum` in global and member positions, expecting “must be imported” plus notes on not-visible definition/declaration from `A.h`. Dependencies/integration: `%S/Inputs/ms-enums`. Risks/study notes: enum forward declarations have Microsoft-specific semantics that modules must preserve.
