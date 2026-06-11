# Research: sources/llvm-project/clang/test/Analysis/pointer-escape-on-conservative-calls.c

Source group: `group-005044-1ff6b4d1005e`
Grouped report: `Docs/researches/groups/group-005044-1ff6b4d1005e_research.md`

## `sources/llvm-project/clang/test/Analysis/pointer-escape-on-conservative-calls.c`
- Purpose: ordering regression for pointer escape notifications on conservative calls.
- Important symbols/configuration: analyzer checker is `debug.AnalysisOrder` with configs `PointerEscape=true` and `PostCall=true`; `main` calls `f(getMem())`.
- Dependencies: `FileCheck` over stderr/stdout ordering.
- Integration role: ensures the engine emits `PostCall` before `PointerEscape` for an unknown returned pointer passed into a call.
- Risks: very sensitive to callback scheduling/order inside the checker manager; small engine refactors can break this without changing user-facing diagnostics.
- Study notes: the test is about event sequencing only, not bug finding.
