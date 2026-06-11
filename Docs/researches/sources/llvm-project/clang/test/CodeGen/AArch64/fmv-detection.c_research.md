# Research: sources/llvm-project/clang/test/CodeGen/AArch64/fmv-detection.c

Source group: `group-005103-af361b4d6523`
Grouped report: `Docs/researches/groups/group-005103-af361b4d6523_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/fmv-detection.c`
Purpose: exhaustive test of runtime FMV resolver generation and feature detection ordering.
Important symbols/configuration: `@fmv = weak_odr ifunc`, many generated `fmv._M...` versions from `target_clones` and `target_version`, external `@__aarch64_cpu_features`, resolver `@fmv.resolver`, and `caller()`.
Dependencies/integration role: validates ifunc-based dispatch, call to `__init_cpu_features_resolver`, exact bitmap tests for each feature group, variant naming, and attribute differences such as `vscale_range(1,16)` for SVE/SME-related versions.
Risks/study notes: this is one of the most brittle files in the set because it fixes exact resolver order, exact bitmasks, and exact generated names. It is the main study reference for how Clang lowers AArch64 FMV into an IR resolver ladder.
