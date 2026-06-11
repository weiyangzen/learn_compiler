# Research: sources/llvm-project/clang/test/Headers/floatneeds.c

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/floatneeds.c`
- Purpose: Tests `__need_*` partial include behavior for `<float.h>` in normal and modules builds.
- Notes: `__need_infinity_nan` should expose only `INFINITY`/`NAN`, not `FLT_MAX`; the split-file layout makes the sequencing explicit and guards against modules leaking more names than the textual include path.
