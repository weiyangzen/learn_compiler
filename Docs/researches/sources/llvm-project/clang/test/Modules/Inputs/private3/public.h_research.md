# Research: sources/llvm-project/clang/test/Modules/Inputs/private3/public.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/private3/public.h`
Includes `private.h` and defines `pub()` calling `priv()`. Role is public header depending on private declaration. Risk/study: tests whether private-use leaks.
