# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/SymbolRewriter.h

Source group: `group-006247-7a5b6a7e3f2a`
Grouped report: `Docs/researches/groups/group-006247-7a5b6a7e3f2a_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/SymbolRewriter.h`
Purpose: declares a symbol-rewriting framework driven by rewrite descriptors, including YAML parsing and a module pass wrapper. Important symbols: `SymbolRewriter::RewriteDescriptor` hierarchy base, `RewriteDescriptorList`, `RewriteMapParser`, and `RewriteSymbolPass` with both new-PM and old-PM glue. Dependencies include YAML AST nodes, `MemoryBuffer`, `Module`, `PreservedAnalyses`, and filesystem-backed mapping files. Risk/study note: this operates at IR symbol level and rewrites references too, so it is stronger than simple linker renaming but also sensitive to descriptor correctness and regex scope.
