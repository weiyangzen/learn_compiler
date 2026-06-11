# Research: sources/llvm-project/clang/include/clang/Frontend/CompilerInvocation.h

Source group: `group-004803-90130392681e`
Grouped report: `Docs/researches/groups/group-004803-90130392681e_research.md`

## `sources/llvm-project/clang/include/clang/Frontend/CompilerInvocation.h`
- Purpose: frontend option bundle plus cc1 argument parsing/regeneration utilities.
- Important symbols/configuration: `CompilerInvocationBase` holds each option family behind `shared_ptr` (`LangOptions`, `TargetOptions`, `DiagnosticOptions`, `HeaderSearchOptions`, `PreprocessorOptions`, `AnalyzerOptions`, `MigratorOptions`, `APINotesOptions`, `CodeGenOptions`, `FileSystemOptions`, `FrontendOptions`, `DependencyOutputOptions`, `PreprocessorOutputOptions`). `CompilerInvocation` deep-copies; `CowCompilerInvocation` uses shallow copy plus mutable copy-on-write getters.
- Dependencies/integration/risk/study notes: `CreateFromArgs`, `ParseDiagnosticArgs`, `ParseLangArgs`, `ParseCodeGenArgs`, `generateCC1CommandLine`, and VFS helpers are the conversion boundary between CLI state and in-memory frontend configuration. Study the distinction between deep and shallow copy carefully: tooling that keeps sub-options alive after the parent object depends on this design.
