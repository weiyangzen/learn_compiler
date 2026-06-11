# Research: sources/llvm-project/clang/lib/StaticAnalyzer/Core/SarifDiagnostics.h

Source group: `group-005005-f0fa97b71396`
Grouped report: `Docs/researches/groups/group-005005-f0fa97b71396_research.md`

## `sources/llvm-project/clang/lib/StaticAnalyzer/Core/SarifDiagnostics.h`
- Purpose: declares `createSarifDiagnosticConsumerImpl()`, the SARIF-only consumer registration entry point.
- Important symbols/configuration: only one public function, taking `PathDiagnosticConsumerOptions`, the consumer list, output path, and `Preprocessor`.
- Dependencies/integration: lightweight interface layer over the implementation in `SarifDiagnostics.cpp`; includes `Preprocessor` and analyzer diagnostic consumer types.
- Risks: none in this file beyond being a thin declaration surface.
- Study notes: this header exists to expose SARIF consumer creation without the extra text consumer added by the broader helper.
