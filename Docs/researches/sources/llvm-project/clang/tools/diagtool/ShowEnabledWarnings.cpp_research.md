# Research: sources/llvm-project/clang/tools/diagtool/ShowEnabledWarnings.cpp

Source group: `group-006100-ef581fe19a69`
Grouped report: `Docs/researches/groups/group-006100-ef581fe19a69_research.md`

## `sources/llvm-project/clang/tools/diagtool/ShowEnabledWarnings.cpp`
Purpose: implements `diagtool show-enabled`, which asks Clang’s diagnostics machinery what warnings are active for a supplied command line.

Important symbols/configuration: `createDiagnostics` builds a `DiagnosticsEngine` via `CreateAndPopulateDiagOpts` and `CompilerInstance::createDiagnostics`; `PrettyDiag` holds name/flag/level; `--levels` and `--no-levels` control severity prefixes. Severity rendering is done by `getCharForLevel`.

Dependencies/integration: this tool integrates with frontend diagnostic option parsing, so it reflects actual Clang warning configuration rather than static metadata alone.

Risks/study notes: it iterates every builtin warning and queries its effective level at an empty `SourceLocation`, which is good for global flags but not context-dependent diagnostics. `Active` is not explicitly sorted before printing.
