# Research: sources/llvm-project/llvm/include/llvm/Analysis/ReplayInlineAdvisor.h

Source group: `group-006161-6a56e32f1155`
Grouped report: `Docs/researches/groups/group-006161-6a56e32f1155_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/ReplayInlineAdvisor.h`
- Purpose: declares an inline advisor that replays prior inlining decisions from remark files to steer current inlining.
- Important symbols/configuration: `CallSiteFormat` controls how source locations are rendered; `ReplayInlinerSettings` defines replay file, scope (`Function`/`Module`), fallback policy, and formatting; `formatCallSiteLocation()` and `getReplayInlineAdvisor()` are helper entry points; `ReplayInlineAdvisor` extends `InlineAdvisor`, wraps an `OriginalAdvisor`, tracks `InlineSitesFromRemarks`, `CallersToReplay`, and a `HasReplayRemarks` status bit.
- Dependencies: depends on `InlineAdvisor`, remarks/debug-location formatting, `FunctionAnalysisManager`, `LLVMContext`, and `Module`.
- Integration role: sits as a policy layer in front of the normal inliner, optionally constraining or overriding advice based on previously recorded optimization remarks.
- Risks/study notes: the header shows the state model but not the parsing logic; fallback behavior and scope filtering are significant for correctness, especially because `hasInlineAdvice()` can gate replay by module-wide or per-caller coverage.
