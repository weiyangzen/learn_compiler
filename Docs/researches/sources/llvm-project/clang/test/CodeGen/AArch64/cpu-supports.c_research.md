# Research: sources/llvm-project/clang/test/CodeGen/AArch64/cpu-supports.c

Source group: `group-005103-af361b4d6523`
Grouped report: `Docs/researches/groups/group-005103-af361b4d6523_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/cpu-supports.c`
Purpose: smaller smoke test for AArch64 `__builtin_cpu_supports` lowering.
Important symbols/configuration: `main`, external `@__aarch64_cpu_features`, and feature queries for `"sb"`, `"sve2-aes+memtag"`, `"sme2+wfxt"`, and unsupported `"avx2"`.
Dependencies/integration role: confirms supported AArch64 feature strings become bitmap checks and that a non-AArch64 feature name folds to a constant-false branch in IR.
Risks/study notes: this is O0-style control-flow coverage, so IR is intentionally simple and branchy. The unsupported `avx2` case is the main negative-path signal.
