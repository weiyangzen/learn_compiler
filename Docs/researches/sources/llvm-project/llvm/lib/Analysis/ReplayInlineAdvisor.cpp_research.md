# Research: sources/llvm-project/llvm/lib/Analysis/ReplayInlineAdvisor.cpp

Source group: `group-006259-c119277c971c`
Grouped report: `Docs/researches/groups/group-006259-c119277c971c_research.md`

## `sources/llvm-project/llvm/lib/Analysis/ReplayInlineAdvisor.cpp`
- Purpose: inline advisor that replays prior inline decisions from optimization-remark logs to stabilize inlining across experiments.
- Important symbols/config: `ReplayInlineAdvisor` constructor, `getReplayInlineAdvisor`, `getAdviceImpl`; uses `ReplayInlinerSettings` fields `ReplayFile`, `ReplayScope`, `ReplayFormat`, `ReplayFallback`; tracks `InlineSitesFromRemarks`, `CallersToReplay`, `HasReplayRemarks`.
- Dependencies: `ReplayInlineAdvisor.h`, `OptimizationRemarkEmitter.h`, `MemoryBuffer`, `LineIterator`, error handling.
- Integration role: parses text remarks of the form `'<callee>' inlined into '<caller>' at callsite ...;`, converts callsite debug locations with `formatCallSiteLocation`, and returns `DefaultInlineAdvice` carrying either forced-inline or negative advice. Falls back to always/never/original-advisor policy when no replay match exists.
- Risks/study notes: parsing is brittle by design and tied to remark text format. Replay identity is based on callee name plus formatted callsite location, so debug-info drift or formatting differences can invalidate matches. Constructor hard-fails on unreadable or malformed remark files.
