# Research: sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Frontend/TUSummaryExtractorFrontendAction.cpp

Source group: `group-004959-747ae176ad8a`
Grouped report: `Docs/researches/groups/group-004959-747ae176ad8a_research.md`

## `sources/llvm-project/clang/lib/ScalableStaticAnalysisFramework/Frontend/TUSummaryExtractorFrontendAction.cpp`
- Purpose: wraps a normal frontend action with TU summary extraction and serialization.
- Important symbols/config: `parseOutputFileFormatAndPathOrReportError`, `reportUnrecognizedExtractorNames`, `makeTUSummaryExtractors`, internal `TUSummaryRunner`, `TUSummaryExtractorFrontendAction::CreateASTConsumer`. Uses frontend options `SSAFTUSummaryFile` and `SSAFExtractSummaries`.
- Dependencies: Clang frontend/diagnostics/AST consumer APIs, `SerializationFormatRegistry`, `ExtractorRegistry`, `TUSummaryBuilder`, `TUSummary`, LLVM path/string utilities, I/O sandbox support.
- Integration role: command-line entrypoint glue. It validates requested format/extractors, multiplexes AST consumers so extraction runs alongside the wrapped action, keeps AST alive for both, and writes the summary after parsing.
- Risks: output format detection is extension-based and strips the extension before validation but still writes to the original path; comment/implementation imply the registry key is the extension text without the leading dot. Sandboxing is explicitly disabled during write via `scopedDisable()`. Failure to write only emits a warning diagnostic.
- Study notes: the constructor sequencing of `TUSummaryRunner` is deliberate because extractors need a `TUSummaryBuilder` referencing a fully alive `TUSummary`; `MultiplexConsumer::Consumers` is assigned after base construction.
