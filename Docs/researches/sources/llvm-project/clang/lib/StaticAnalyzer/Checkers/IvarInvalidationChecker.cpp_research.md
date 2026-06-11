# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/IvarInvalidationChecker.cpp

Source group: `group-004992-c806623f046e`
Grouped report: `Docs/researches/groups/group-004992-c806623f046e_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Checkers/IvarInvalidationChecker.cpp`
- Purpose and role: AST-based Objective-C annotation checker that verifies classes with invalidatable ivars declare/define invalidation methods and that those methods nil out or invalidate all required ivars/properties.
- Important symbols and dependencies: annotation strings `objc_instance_variable_invalidator` and `_partial`; `ChecksFilter` enables two logical checks; `IvarInvalidationCheckerImpl` builds tracked ivar sets plus property/ivar/accessor maps; `MethodCrawler` walks method bodies looking for nil assignments, property setter/getter use, or calls to invalidation methods.
- Risks and study notes: heavily heuristic around property-to-ivar matching (`property`, `_property`, synthesized ivars); trusts `[self invalidator]` as full invalidation and treats “set to zero/nil” as the signal; partial invalidators are accumulated first, then full invalidators are checked; this is source-structure analysis, not path-sensitive runtime reasoning.
