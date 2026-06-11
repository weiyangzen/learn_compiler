# Research: sources/llvm-project/clang/test/Modules/Inputs/PR27513/a.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/PR27513/a.h`
Includes deep `b*.h` chain, defines inline `f()` using `basic_string<char>`, then includes `c.h`. Role is repeated template/import chain regression. Risk/study: many include layers are intentional.
