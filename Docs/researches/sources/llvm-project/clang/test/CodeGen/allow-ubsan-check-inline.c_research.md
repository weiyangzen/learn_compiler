# Research: sources/llvm-project/clang/test/CodeGen/allow-ubsan-check-inline.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/allow-ubsan-check-inline.c`
Purpose: checks how `llvm.allow.ubsan.check` decisions are duplicated or not under inlining, using pass remarks as the observable signal. Important symbols/config: `overflow`, `test`, `-Rpass=lower-allow-check`, `-fno-inline`, and count checks `NOINL-COUNT-1` vs `INLINE-COUNT-5`; integration is optimizer/pass-pipeline behavior for allowed-check lowering. Risks/study notes: remark-count tests are sensitive to inlining decisions, so they intentionally pin a specific policy.
