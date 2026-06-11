# Research: sources/llvm-project/clang/tools/diagtool/ListWarnings.cpp

Source group: `group-006100-ef581fe19a69`
Grouped report: `Docs/researches/groups/group-006100-ef581fe19a69_research.md`

## `sources/llvm-project/clang/tools/diagtool/ListWarnings.cpp`
Purpose: implements `diagtool list-warnings`, enumerating warning/extension diagnostics and their `-W` flags plus simple statistics.

Important symbols/configuration: class-local `Entry` pairs diagnostic name with warning flag; `run` filters out notes, trap diagnostics, and non-warning diagnostics using `DiagnosticIDs`. It builds `Flagged`, `Unflagged`, and a `flagHistogram`.

Dependencies/integration: reads builtin diagnostic metadata and diagnostic classification helpers from `clang::DiagnosticIDs`.

Risks/study notes: output ordering follows `getBuiltinDiagnosticsByName()` rather than explicit sorting of the `Entry` vectors. Statistics assume there is at least one flagged warning when computing averages.
