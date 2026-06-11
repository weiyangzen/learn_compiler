# Research: sources/llvm-project/clang/test/Driver/woa-fp.c

Source group: `group-005820-c027e19d7699`
Grouped report: `Docs/researches/groups/group-005820-c027e19d7699_research.md`

## `sources/llvm-project/clang/test/Driver/woa-fp.c`
Checks frame-pointer policy on Windows ARM/Itanium: default keeps frame pointers across optimization levels, `-fomit-frame-pointer` disables, `-fno-omit-frame-pointer` re-enables `-mframe-pointer=all`. This is ABI/debugging relevant and documents a Windows-specific default.
