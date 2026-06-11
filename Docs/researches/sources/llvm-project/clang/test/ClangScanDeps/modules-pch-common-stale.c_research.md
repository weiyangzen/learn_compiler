# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-pch-common-stale.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-pch-common-stale.c`
Incremental-build regression around a PCH and TU sharing a common module input. `mod_common.h` is first built with `MOD_COMMON_MACRO=0`, then rewritten to `1`, and the second TU scan must invalidate stale module state and discover new dependency `mod_tu_extra`; key integration role is ensuring PCH-derived module state does not mask TU-side rebuild needs.
