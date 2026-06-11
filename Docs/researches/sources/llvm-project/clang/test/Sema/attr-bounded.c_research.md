# Research: sources/llvm-project/clang/test/Sema/attr-bounded.c

Source group: `group-006047-b1010955bbc6`
Grouped report: `Docs/researches/groups/group-006047-b1010955bbc6_research.md`

## `sources/llvm-project/clang/test/Sema/attr-bounded.c`
Purpose: acceptance test for OpenBSD `__bounded__` extensions on function declarations. Important symbols are `read`, `readlink`, `fread`, and `getwd` with different bounded modes (`__buffer__`, `__string__`, `__size__`, `__minbytes__`). Dependencies are attribute parsing only; no diagnostics expected. Integration role: preserves parser compatibility with nonstandard libc annotations. Risk/study note: semantic meaning is not exercised here.
