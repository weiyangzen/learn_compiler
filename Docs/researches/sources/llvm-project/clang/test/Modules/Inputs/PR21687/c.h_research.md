# Research: sources/llvm-project/clang/test/Modules/Inputs/PR21687/c.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/PR21687/c.h`
Includes `a.h`, defines inline copy construction `f()`, then includes `b.h` and creates globals `x, y(x)`. Role is combined copy/new/global-init stress. Risk/study: multiple construction forms exercise deserialization order.
