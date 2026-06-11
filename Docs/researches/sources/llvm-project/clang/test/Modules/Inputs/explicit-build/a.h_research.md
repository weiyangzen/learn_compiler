# Research: sources/llvm-project/clang/test/Modules/Inputs/explicit-build/a.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/explicit-build/a.h`
Errors unless building module `a` or PCH, then defines `const int a = 1;`. Role is verifying `__building_module(a)` macro during explicit builds. Risk/study: macro state is the contract.
