# Research: sources/llvm-project/clang/test/Modules/Inputs/odr_hash-Friend/Bad.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/odr_hash-Friend/Bad.h`
Defines `iterator::Compare`/friend `Check` with explicit `return;`, then `Box` and instantiated `Box<> B;`. Role is one side of ODR-hash comparison. Risk/study: subtle body spelling changes should affect hashes.
