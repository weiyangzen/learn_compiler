# Research: sources/llvm-project/clang/test/Modules/Inputs/glob-delete-with-virtual-dtor/glob-delete-with-virtual-dtor.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/glob-delete-with-virtual-dtor/glob-delete-with-virtual-dtor.h`
Defines classes `H` and `S` with class-specific `operator delete` and virtual dtors; `in_h_tests` uses `::delete` on `H*`. Role is global-delete lookup with virtual-dtor fixture. Risk/study: distinction between global and class delete is the bug surface.
