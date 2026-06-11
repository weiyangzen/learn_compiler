# Research: sources/llvm-project/llvm/include/llvm/LTO/legacy/LTOCodeGenerator.h

Source group: `group-006219-d7d5974b9d7c`
Grouped report: `Docs/researches/groups/group-006219-d7d5974b9d7c_research.md`

## `sources/llvm-project/llvm/include/llvm/LTO/legacy/LTOCodeGenerator.h`
- Purpose: legacy C++ driver behind the old `lto_code_gen_t` API, handling merged-module optimization and code generation.
- Important symbols: `LTOCodeGenerator` methods for module ingestion (`addModule`, `setModule`), target/debug options, preservation/internalization controls, debug-option parsing, IR dumping, optimization, single-file/object-buffer compilation, parallel partitioned compilation, diagnostics; global option `EnableLTOInternalization`.
- Dependencies/integration: wraps `lto::Config`, `LTOModule`, `TargetMachine`, `Linker`, optimization remarks, and legacy command-line option plumbing.
- Risks/study notes: stateful lifecycle is important: adding modules resets verification state, `verifyMergedModuleOnce` gates later work, and several booleans (`ShouldInternalize`, `ShouldEmbedUselists`, `ShouldRestoreGlobalsLinkage`) alter emitted symbol/linkage behavior; this is legacy API surface alongside the newer `lto::LTO`.
