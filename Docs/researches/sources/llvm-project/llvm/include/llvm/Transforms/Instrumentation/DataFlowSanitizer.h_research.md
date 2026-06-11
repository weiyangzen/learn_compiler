# Research: sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/DataFlowSanitizer.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/DataFlowSanitizer.h`
Purpose: declares the DataFlowSanitizer module pass and its ABI-list/file-system configuration. Key symbols: `DataFlowSanitizerPass`, `ABIListFiles`, `FS`, constructor defaults to `vfs::getRealFileSystem()`, `LLVM_ABI run`. Dependencies: VFS and module PM. Integration: instrumentation is parameterized by external ABI list files, making filesystem abstraction part of the pass contract. Risks/study notes: behavior can vary with injected `FileSystem`; external ABI lists are part of the effective build configuration.
