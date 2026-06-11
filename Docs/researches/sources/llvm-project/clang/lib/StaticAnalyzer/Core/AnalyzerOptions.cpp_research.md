# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Core/AnalyzerOptions.cpp

Source group: `group-004999-0fa1b85140d2`
Grouped report: `Docs/researches/groups/group-004999-0fa1b85140d2_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/AnalyzerOptions.cpp`
- Purpose: implements option parsing/access helpers for analyzer-wide and checker-specific string-backed configuration.
- Important symbols: `printFormattedEntry`, `getExplorationStrategy`, `getCTUPhase1Inlining`, `getIPAMode`, `mayInlineCXXMemberFunction`, `getCheckerStringOption`, `getCheckerBooleanOption`, `getCheckerIntegerOption`.
- Dependencies: LLVM `StringSwitch`, `formatted_raw_ostream`, `Twine`, `assert`, analyzer config table.
- Integration role: converts stored string config into typed enums/bools/ints and resolves checker option lookup through dotted parent namespaces.
- Risks: invalid values are enforced by `assert`/`llvm_unreachable`, so validation is expected to have happened earlier in registry/config processing; parent-option search trims checker names by `.` components.
- Study notes: `printFormattedEntry` does simple word wrapping by splitting on spaces once the formatted stream column exceeds `MinLineWidth`.
