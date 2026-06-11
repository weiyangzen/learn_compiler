# Research: sources/llvm-project/clang/test/PCH/multiple-include-pch.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/multiple-include-pch.c`
Purpose: checks behavior when multiple PCH files built from the same source are passed with repeated `-include-pch`. The `HEADER` split guarantees the second phase emits `#warning parsed this` if the main file still parses correctly and sees `x`. Risk is double-include PCH handling suppressing or duplicating the source body.
