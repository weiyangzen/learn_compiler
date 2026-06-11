# Research: sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/CallDescription.h

Source group: `group-004815-a12c57d1864a`
Grouped report: `Docs/researches/groups/group-004815-a12c57d1864a_research.md`

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/PathSensitive/CallDescription.h`
Purpose: declarative matcher for calls by mode, qualified name, argument count, and parameter count, plus immutable map/set wrappers for checker dispatch. Important symbols are `CallDescription::Mode`, `matches()/matchesAsWritten()`, `CallDescriptionMap<T>`, `CallDescriptionSet`, and alias `CDM`; the design supports both path-sensitive `CallEvent` matching and weaker syntax-only `CallExpr` matching. Integration role is reusable checker-side call classification; risks are linear lookup scalability and possible imprecision when using `matchesAsWritten()` because it lacks runtime/callee-resolution information.
