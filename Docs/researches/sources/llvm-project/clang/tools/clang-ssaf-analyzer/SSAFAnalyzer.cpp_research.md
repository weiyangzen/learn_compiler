# Research: sources/llvm-project/clang/tools/clang-ssaf-analyzer/SSAFAnalyzer.cpp

Source group: `group-006099-3c360a15bee6`
Grouped report: `Docs/researches/groups/group-006099-3c360a15bee6_research.md`

## `sources/llvm-project/clang/tools/clang-ssaf-analyzer/SSAFAnalyzer.cpp`
Purpose: SSAF whole-program analysis driver that reads an `LUSummary`, runs selected or all analyses, and writes a `WPASuite`. Important symbols: CLI options for input/output/analysis/plugin loading, `AnalyzerInput`, `validate`, and `analyze` using `AnalysisDriver`. Dependencies: SSAF `LUSummary`, whole-program analysis driver/name types, tool utilities, and force-linker registration hook. Integration role: post-link analysis phase in the SSAF pipeline, downstream of TU/LU summary production. Risks/study notes: validation is minimal beyond non-empty analysis names and format-path resolution; failure handling is delegated to shared `fail()` helpers.
