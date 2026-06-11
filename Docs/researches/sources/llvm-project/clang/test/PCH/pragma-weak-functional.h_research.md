# Research: sources/llvm-project/clang/test/PCH/pragma-weak-functional.h

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/pragma-weak-functional.h`
Helper header with four `#pragma weak` functional aliases among `undecfunc_alias{1..4}` and `undecfunc`. It is intentionally small but covers alias-to-alias and alias-to-target cases. Risk area is alias graph handling after PCH load.
