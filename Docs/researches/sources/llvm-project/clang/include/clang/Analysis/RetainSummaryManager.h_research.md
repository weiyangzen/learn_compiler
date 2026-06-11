# Research: sources/llvm-project/clang/include/clang/Analysis/RetainSummaryManager.h

Source group: `group-004780-3e9aae8d58af`
Grouped report: `Docs/researches/groups/group-004780-3e9aae8d58af_research.md`

## `sources/llvm-project/clang/include/clang/Analysis/RetainSummaryManager.h`
- Purpose: declares the retain-count checker’s summary system for Objective-C, Core Foundation, and OSObject APIs, describing ownership effects of calls without fully inlining implementations.
- Important symbols: `ObjKind`, `ArgEffectKind`, `ArgEffect`, and `RetEffect` model ownership transitions; `RetainSummary` stores per-argument/default/receiver/`this` effects plus return effect; `RetainSummaryManager` owns caches for functions and ObjC selectors, default ARC/non-ARC policies, annotation handling, and summary synthesis helpers.
- Dependencies/integration: depends on AST decl/attr/types, `AnyCall`, selector helpers, immutable maps, and `FoldingSet`; it is an analysis policy layer feeding the retain-count checker and related call evaluation logic. Risks/study notes: summary precision hinges on annotations, selector caches, superclass fallback, and ARC mode; the global `using namespace clang;` / `using namespace ento;` in a header is notable and increases namespace bleed risk for includers.
