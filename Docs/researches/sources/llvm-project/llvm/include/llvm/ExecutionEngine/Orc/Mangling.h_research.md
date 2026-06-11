# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/Mangling.h

Source group: `group-006192-45a0cc750acb`
Grouped report: `Docs/researches/groups/group-006192-45a0cc750acb_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/Mangling.h`
- Purpose: symbol-name mapping utilities from IR/global values into ORC linker names.
- Important symbols: `MangleAndInterner` and `IRSymbolMapper` with `ManglingOptions { EmulatedTLS }` plus static `add`.
- Dependencies / integration: depends on `ExecutionSession`, `DataLayout`, `ThreadSafeModule`, and IR `GlobalValue`. Used broadly when scanning IR into `MaterializationUnit` symbol tables and when performing user lookups by unmangled name.
- Risks / study notes: `EmulatedTLS` is the key config bit surfaced here; it affects symbol expansion and can make symbol-to-definition mapping non-1:1. Any mismatch between mangling options and codegen target options can cause lookup failures.
