# Research: sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-armv9.5-a.c

Source group: `group-005816-d35b50dc7e3a`
Grouped report: `Docs/researches/groups/group-005816-d35b50dc7e3a_research.md`

## `sources/llvm-project/clang/test/Driver/print-enabled-extensions/aarch64-armv9.5-a.c`
Purpose: extends the architecture-profile ladder to `-march=armv9.5-a`. The visible new checks are `FEAT_CPA`, `FEAT_FAMINMAX`, and `FEAT_LUT`, on top of the already broad v9.4 set. Integration role: catches profile-regression bugs when new Armv9.5 capabilities are wired into the driver. Risk/study: concise delta file; compare directly against `armv9.4-a` to see what the driver considers the v9.5 increment.
