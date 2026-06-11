# Research: sources/llvm-project/clang/test/Modules/Inputs/odr_hash-Unresolved/class.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/odr_hash-Unresolved/class.h`
Defines template class `S` with member function `run()` calling `A::Check`. Role is unresolved-name ODR-hash fixture. Risk/study: repeated unresolved qualified call should hash stably.
