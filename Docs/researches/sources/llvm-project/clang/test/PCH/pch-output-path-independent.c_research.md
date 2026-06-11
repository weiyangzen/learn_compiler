# Research: sources/llvm-project/clang/test/PCH/pch-output-path-independent.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/pch-output-path-independent.c`
Purpose: determinism test proving output location does not affect PCH bytes. It builds the same source into `%t/a/t1.pch` and `%t/b/t2.pch` and diffs them. Risk is serialized absolute output path leakage.
