# Research: sources/llvm-project/clang/test/Driver/ignored-pch.cpp

Source group: `group-005811-928a22654cff`
Grouped report: `Docs/researches/groups/group-005811-928a22654cff_research.md`

## `sources/llvm-project/clang/test/Driver/ignored-pch.cpp`
Purpose: exercises `-ignore-pch` precedence for both PCH creation and consumption. Important configuration is the staged temp-directory setup plus `CHECK-EMIT-PCH`, `CHECK-INCLUDE-PCH`, and `CHECK-IGNORE-PCH-NOT`; integration role is to ensure driver cc1 argument emission drops PCH-related flags when requested. Study note: this is mainly an option-suppression/precedence test, not a semantic PCH validation.
