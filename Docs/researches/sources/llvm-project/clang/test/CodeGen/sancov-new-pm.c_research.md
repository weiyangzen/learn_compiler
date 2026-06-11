# Research: sources/llvm-project/clang/test/CodeGen/sancov-new-pm.c

Source group: `group-005774-3bb178e3e5ce`
Grouped report: `Docs/researches/groups/group-005774-3bb178e3e5ce_research.md`

## `sources/llvm-project/clang/test/CodeGen/sancov-new-pm.c`
Purpose: regression test that SanitizerCoverage still runs under the new pass manager with `-fsanitize=fuzzer` at `-O0` and `-O2`. Important symbol is `LLVMFuzzerTestOneInput`, with checks for the expected sanitizer coverage runtime declarations and some optimization-dependent absences. Dependencies are Clang driver fuzzing mode and sanitizer coverage passes; integration role is pass-pipeline validation rather than frontend parsing. Risk/study notes: because it checks only declarations, it mainly catches pass registration/pipeline breakage, not detailed instrumentation placement.
