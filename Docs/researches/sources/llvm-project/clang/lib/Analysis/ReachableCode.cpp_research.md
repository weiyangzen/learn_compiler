# Research: sources/llvm-project/clang/lib/Analysis/ReachableCode.cpp

Source group: `group-004848-71869d561778`
Grouped report: `Docs/researches/groups/group-004848-71869d561778_research.md`

## `sources/llvm-project/clang/lib/Analysis/ReachableCode.cpp`
- Purpose: performs flow-sensitive, path-insensitive CFG reachability analysis and reports unreachable code with heuristics to suppress unhelpful warnings.
- Important symbols: configuration-value detection (`isConfigurationValue`, `isExpandedFromConfigurationMacro`), traversal core (`scanFromBlock`, `scanMaybeReachableFromBlock`), `DeadCodeScan`, `GetUnreachableLoc`, and `reachable_code::FindUnreachableCode`.
- Dependencies: AST expressions/statements, `CFG`, `AnalysisDeclContext`, `Preprocessor`, `ParentMap`, `BitVector`.
- Integration role: powers unreachable-code diagnostics while distinguishing always-unreachable code from conditionally disabled/configuration-guarded regions.
- Risks: macro/configuration heuristics are intentionally imprecise and conservative; macro-expanded dead statements are treated as maybe reachable to avoid noisy warnings; dead-return detection walks across destructor-related CFG structure and may be subtle; coroutine statements are specially exempted.
- Study notes: there are two passes conceptually: forward marking of maybe-reachable blocks, then backward root search/reporting through unreachable regions. `getPossiblyUnreachableBlock()` handling is central to the “sometimes unreachable” behavior.
