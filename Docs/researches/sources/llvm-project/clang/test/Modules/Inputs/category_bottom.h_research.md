# Research: sources/llvm-project/clang/test/Modules/Inputs/category_bottom.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/category_bottom.h`
Imports `category_left`, defines category `Foo(Bottom)`, then imports `category_right` and defines `LeftFoo(Bottom)`. Role is category merge order across imports. Risk/study: import sequence affects visible categories/protocols.
