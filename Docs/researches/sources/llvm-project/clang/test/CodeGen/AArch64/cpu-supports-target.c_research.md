# Research: sources/llvm-project/clang/test/CodeGen/AArch64/cpu-supports-target.c

Source group: `group-005103-af361b4d6523`
Grouped report: `Docs/researches/groups/group-005103-af361b4d6523_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/cpu-supports-target.c`
Purpose: tests AArch64 `__builtin_cpu_supports` lowering plus interaction with per-function `target(...)` attributes.
Important symbols/configuration: external `@__aarch64_cpu_features`; functions `check_all_features`, `neon_code`, `sve_code`, `code`, `test_versions`, and `test_long`. `neon_code` uses `target("simd")`; `sve_code` uses `target("sve")`.
Dependencies/integration role: verifies string parsing into feature-bit masks, direct bitmap tests against `@__aarch64_cpu_features`, and correct target attributes such as `"+fp-armv8,+neon"` or `"+fp-armv8,+fullfp16,+sve"` plus `vscale_range(1,16)`.
Risks/study notes: numeric masks are hard-coded, so any feature-bit renumbering or dependency-policy changes will ripple here. This file is useful for understanding which feature strings are accepted in grouped `__builtin_cpu_supports` queries.
