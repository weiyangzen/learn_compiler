# Research: sources/llvm-project/clang/test/CodeGen/safestack-attr.cpp

Source group: `group-005774-3bb178e3e5ce`
Grouped report: `Docs/researches/groups/group-005774-3bb178e3e5ce_research.md`

## `sources/llvm-project/clang/test/CodeGen/safestack-attr.cpp`
Purpose: confirms `no_sanitize("safe-stack")` suppresses the `safestack` function attribute even when SafeStack is globally enabled. Important symbol is `foo`; the test only checks attribute absence. Dependencies are `-fsanitize=safe-stack` and LLVM IR attribute emission; integration role is per-function sanitizer opt-out behavior. Risk/study notes: this is small but important because attribute suppression must win over driver-wide sanitizer enablement.
