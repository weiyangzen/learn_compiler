# Research: sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/ThreadSanitizer.h

Source group: `group-006245-9b7ceee46d36`
Grouped report: `Docs/researches/groups/group-006245-9b7ceee46d36_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Instrumentation/ThreadSanitizer.h`
Purpose: declares TSan function and module passes. Key symbols: `ThreadSanitizerPass`, `ModuleThreadSanitizerPass`, both `LLVM_ABI run`. Dependencies: function/module PM. Integration: split between per-function race-check instrumentation and module-level ctor/init setup. Risks/study notes: comments are partly malformed in the header, but runtime declaration insertion and global setup are still part of the visible design.
