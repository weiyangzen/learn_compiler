# Research: sources/llvm-project/clang/test/Modules/Inputs/set-pure-crash/b.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/set-pure-crash/b.h`
Includes `a.h` and `c.h`, defines template `foo`, and class `Child : Base<Tag>` whose `func()` calls `foo([](){})`. Role is pure-virtual/lambda/template crash regression.
