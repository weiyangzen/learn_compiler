# Research: sources/llvm-project/clang/test/Driver/win-macho-unwind.c

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/win-macho-unwind.c`
Checks that `x86_64-pc-win32-macho` does not automatically enable `-funwind-tables=2`. This is narrow but ABI-relevant because unwind table defaults vary by object format.
