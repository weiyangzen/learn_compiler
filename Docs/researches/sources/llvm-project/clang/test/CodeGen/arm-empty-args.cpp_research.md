# Research: sources/llvm-project/clang/test/CodeGen/arm-empty-args.cpp

Source group: `group-005739-cf67c06400b0`
Grouped report: `Docs/researches/groups/group-005739-cf67c06400b0_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-empty-args.cpp`
Purpose: covers ABI treatment of empty and near-empty structs in C, C++, old Clang ABI compatibility mode, WatchOS AAPCS16, and variadic argument consumption. Important symbols are `Empty`, `SuperEmpty`, `SortOfEmpty`, plus the `va_arg` tests that prove whether the type consumes stack/register space. This is a fragile ABI-compat file; study it when debugging record-classification or varargs layout regressions.
