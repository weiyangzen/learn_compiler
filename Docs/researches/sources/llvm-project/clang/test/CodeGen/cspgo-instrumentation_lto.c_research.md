# Research: sources/llvm-project/clang/test/CodeGen/cspgo-instrumentation_lto.c

Source group: `group-005764-f0965a3ba2b9`
Grouped report: `Docs/researches/groups/group-005764-f0965a3ba2b9_research.md`

## `sources/llvm-project/clang/test/CodeGen/cspgo-instrumentation_lto.c`
- Purpose: analogous CSPGO pass-manager test for full LTO, separating prelink and postlink expectations.
- Important symbols/configuration: prelink compile with `-flto` expects `Use` plus `GenCreateVar` but not `Gen`; postlink IR compile expects `Gen` only; cs-profile mode expects `Use` once prelink and once postlink.
- Dependencies/integration/risk/study notes: integration target is LTO pipeline staging; key study point is that instrumentation generation is deferred until postlink, while profile use may run in both phases depending on profile kind.
