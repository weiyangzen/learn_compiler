# Research: sources/llvm-project/clang/test/CodeGen/allow-ubsan-check.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/allow-ubsan-check.c`
Purpose: comprehensive IR-pattern test for `llvm.allow.ubsan.check` integration with divide-by-zero, signed overflow, null, and local-bounds sanitizers in abort/trap/recover modes. Important symbols/config: functions `div`, `null`, `overflow`, `lbounds`, sanitizer option combinations, handler calls like `__ubsan_handle_*`, `llvm.ubsantrap`, profiling metadata, and `!nosanitize`; integration is sanitizer guard generation and control-flow shaping. Risks/study notes: this is dense but critical coverage for check gating, handler selection, branch weights, and metadata preservation across several sanitizer kinds.
