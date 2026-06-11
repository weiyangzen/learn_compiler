# Research: sources/llvm-project/clang/test/PCH/macro-redef.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/macro-redef.c`
Purpose: checks that macro redefinitions serialized into chained PCHs do not later surface as ambiguous macro state. `M1` and `M2` are redefined in different conditional phases (`HEADER1` / `HEADER2`), then referenced through a deliberate `int x` redefinition to prove the last visible macro binding is stable. Risk is duplicated or merged macro history across chained PCHs.
