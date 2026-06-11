# Research: sources/llvm-project/llvm/examples/Kaleidoscope/include/KaleidoscopeJIT.h

Source group: `group-006146-8cc8f6059c61`
Grouped report: `Docs/researches/groups/group-006146-8cc8f6059c61_research.md`

## `sources/llvm-project/llvm/examples/Kaleidoscope/include/KaleidoscopeJIT.h`
Small ORCv2 wrapper for the modern Kaleidoscope tutorials, encapsulating an `ExecutionSession`, `DataLayout`, `MangleAndInterner`, `RTDyldObjectLinkingLayer`, `IRCompileLayer`, and the main `JITDylib`. `Create`, `addModule`, and `lookup` are the main integration surface; it automatically exposes current-process symbols and adds COFF-specific responsibility/flag tweaks, while intentionally omitting higher-level policies like transforms, lazy reexports, caches, or resource-removal helpers.
