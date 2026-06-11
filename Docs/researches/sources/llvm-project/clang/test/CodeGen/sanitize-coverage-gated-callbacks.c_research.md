# Research: sources/llvm-project/clang/test/CodeGen/sanitize-coverage-gated-callbacks.c

Source group: `group-005774-3bb178e3e5ce`
Grouped report: `Docs/researches/groups/group-005774-3bb178e3e5ce_research.md`

## `sources/llvm-project/clang/test/CodeGen/sanitize-coverage-gated-callbacks.c`
Purpose: checks gated sanitizer-coverage callbacks, where instrumentation is conditioned on `__sancov_should_track`, and validates incompatible mode diagnostics. Important symbols/configuration are `foo`, global `x`, `-fsanitize-coverage=trace-pc-guard[,trace-cmp]`, and `-mllvm -sanitizer-coverage-gated-trace-callbacks={0,1}`; checks cover emitted `__DATA,__sancov_gate` section, gated branching, trace-cmp placement, and errors for unsupported coverage modes. Dependencies are Clang driver, sanitizer coverage, and Apple arm64 section naming; integration role is instrumentation policy control at IR level. Risk/study notes: gating changes control flow and profiling metadata, so it can affect coverage fidelity and performance.
