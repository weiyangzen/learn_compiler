# Research: sources/llvm-project/clang/test/Modules/Inputs/PR28332/a.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/PR28332/a.h`
Includes `b.h`, defines class `A` with `SmallVector<char, 8>`, then includes `c.h`. Role is textual-header shadowing/merge regression. Risk/study: constructor privacy and post-include layout not important; repeated textual include is.
