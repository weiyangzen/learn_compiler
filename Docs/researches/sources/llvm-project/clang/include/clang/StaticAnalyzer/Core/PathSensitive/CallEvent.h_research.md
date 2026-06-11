# Research: sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/CallEvent.h

Source group: `group-004815-a12c57d1864a`
Grouped report: `Docs/researches/groups/group-004815-a12c57d1864a_research.md`

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/CallEvent.h`
Purpose: the analyzer’s core abstraction for path-sensitive calls across C, C++, blocks, Objective-C, allocation, destruction, and inherited constructors. Important symbols are `CallEvent` base state (`ProgramStateRef`, `LocationContext`, origin, CFG element ref), `RuntimeDefinition`, many specialized subclasses, `CallEventRef` intrusive lifetime wrapper, and `CallEventManager` bump-allocated factory with size-equality constraints across subclasses. Integration role is unifying call evaluation, invalidation, inlining, argument/parameter modeling, and runtime dispatch for `ExprEngine` and checkers; major risks are heavy semantic complexity, hidden state obsolescence during call evaluation, and numerous argument-index adjustments for special call kinds that checker authors must respect.
