# Research: sources/llvm-project/clang/test/PCH/type-aware-destroying-new-and-delete-pch.cpp

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/type-aware-destroying-new-and-delete-pch.cpp`
Purpose: codegen regression for type-aware destroying new/delete behavior when class/operator definitions come from a PCH. It depends on `Inputs/type_aware_destroying_new_delete.h`, calls an in-PCH helper, then allocates/deletes `A` through `E` in the TU. Risk is wrong delete overload selection or missed special semantics after PCH load.
