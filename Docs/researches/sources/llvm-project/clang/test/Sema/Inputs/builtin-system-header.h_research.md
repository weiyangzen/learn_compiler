# Research: sources/llvm-project/clang/test/Sema/Inputs/builtin-system-header.h

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/Inputs/builtin-system-header.h`
Purpose: tiny system-header fixture around `_InterlockedOr64` intrinsic declaration pragmas. Key symbols are `#pragma intrinsic(_InterlockedOr64)` and `MACRO(x,y)`. Role: tests whether intrinsic recognition and diagnostics behave the same when the pragma appears before or after a macro in a system-header context.
