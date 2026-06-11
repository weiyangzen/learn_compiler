# Research: sources/llvm-project/clang/test/CodeGen/ext-int-sanitizer.cpp

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/ext-int-sanitizer.cpp`
Purpose: verifies UBSan instrumentation for `_BitInt` with bounds, enum, float-cast overflow, truncation, sign change, divide-by-zero, shifts, and overflow checks. Functions like `Bounds`, `Enum`, `FloatOverflow`, `UIntTruncation`, `SignedIntegerOverflow`, `UnsignedIntegerOverflow` matter; study note is sanitizer lowering must understand arbitrary-width integer trunc/extend semantics.
