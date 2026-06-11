# Research: sources/llvm-project/clang/test/PCH/pragma-diag.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/pragma-diag.c`
Purpose: simple diagnostic-state persistence test. The PCH phase sets `#pragma clang diagnostic ignored "-Wtautological-compare"`, and the use phase contains `int b = a==a;`, which should remain warning-free. Risk is pragma mappings not surviving PCH load.
