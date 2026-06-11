# Research: sources/llvm-project/llvm/lib/LTO/LTOCodeGenerator.cpp

Source group: `group-006354-9f960ea6dc81`
Grouped report: `Docs/researches/groups/group-006354-9f960ea6dc81_research.md`

## `sources/llvm-project/llvm/lib/LTO/LTOCodeGenerator.cpp`
- Purpose: implements the legacy libLTO code-generation API on top of newer backend utilities.
- Key symbols: `LTOCodeGenerator` methods `addModule`, `setModule`, `determineTarget`, `optimize`, `compileOptimizedToFile`, `compileOptimized`, `applyScopeRestrictions`, `restoreLinkageForExternals`, `verifyMergedModuleOnce`; diagnostic plumbing via `setDiagnosticHandler`, `DiagnosticHandler`, `emitError`, `emitWarning`.
- Dependencies/integration: reuses `lto::backend`, `lto::opt`, optimization-remark/stat setup, `Linker`, `internalizeModule`, `updateCompilerUsed`, whole-program devirt visibility helpers, and target machinery. It is the compatibility layer for old linker integrations.
- Risks/study notes: error handling is mixed: some paths report through callbacks, others call `report_fatal_error`, and `compileOptimized` asserts backend success instead of surfacing an `Error`. AIX has a special external-assembler path with temp-file/process management. Scope restriction logic preserves requested linker symbols by forcing them into `llvm.compiler.used`.
