# Research: sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/BugReporter/BugReporterVisitors.h

Source group: `group-004814-1e82db14ed22`
Grouped report: `Docs/researches/groups/group-004814-1e82db14ed22_research.md`

## `sources/llvm-project/clang/include/clang/StaticAnalyzer/Core/BugReporter/BugReporterVisitors.h`
- Purpose: Declares the visitor framework used to enrich path-sensitive bug traces with custom notes, value tracking, suppression heuristics, and special-purpose explanations.
- Important symbols/configuration: `BugReporterVisitor`, namespace `bugreporter` with `TrackingKind`, `TrackingOptions`, `StoreInfo`, `Tracker`, `ExpressionHandler`, `StoreHandler`, `TrackingBugReporterVisitor`, free helpers `trackExpressionValue`, `trackStoredValue`, `getDerefExpr`. Concrete visitors include `TrackConstraintBRVisitor`, `NilReceiverBRVisitor`, `ConditionBRVisitor`, `LikelyFalsePositiveSuppressionBRVisitor`, `UndefOrNullArgVisitor`, `SuppressInlineDefensiveChecksVisitor`, `TagVisitor`, `NoStateChangeFuncVisitor`, `NoStoreFuncVisitor`.
- Dependencies: Uses program points, SVals, ranged constraints, exploded nodes, call events, path diagnostics, regions, and AST expressions/statements.
- Integration role: This is the analyzer’s diagnostic-explanation toolkit. Checkers attach visitors to `PathSensitiveBugReport`s to recover value origins, explain condition assumptions, suppress known false positives, and summarize no-op callees.
- Risks: Visitor interaction is complex: tracking can add more visitors during traversal; suppression visitors can invalidate reports late; `NoStateChangeFuncVisitor` lazily computes frame modifications and caches by stack frame. Misapplied tracking kind changes pruning and noise profile.
- Study notes: The `Tracker` subsystem is a reusable mini-framework inside the visitor layer. It separates expression tracking from store-note emission and allows checker-specific handlers to override defaults.
