# Research: sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/SanitizerBinaryMetadata.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/SanitizerBinaryMetadata.h`
Purpose: declares module pass emitting sanitizer metadata for binary-analysis sanitizers. Key symbols: `SanitizerBinaryMetadataOptions` (`Covered`, `Atomics`, `UAR`), bit constants, section-name constants `sanmd_covered`/`sanmd_atomics`, `IgnorelistFiles`, `VFS`. Dependencies: VFS, `Instrumentation.h`, module/function IR types. Integration: explicitly post-optimization metadata emission with ignorelist and section-name ABI surface. Risks/study notes: bit positions and section strings are binary-tooling contracts; ignorelists and VFS make emitted metadata environment-dependent.
