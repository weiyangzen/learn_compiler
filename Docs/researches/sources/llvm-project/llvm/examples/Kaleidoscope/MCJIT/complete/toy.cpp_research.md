# Research: sources/llvm-project/llvm/examples/Kaleidoscope/MCJIT/complete/toy.cpp

Source group: `group-006146-8cc8f6059c61`
Grouped report: `Docs/researches/groups/group-006146-8cc8f6059c61_research.md`

## `sources/llvm-project/llvm/examples/Kaleidoscope/MCJIT/complete/toy.cpp`
Full MCJIT-backed Kaleidoscope REPL: lexer/parser/AST/LLVM IR codegen plus command-line options for `-input-IR`, verbosity, prompt suppression, module dumping, lazy compilation, and object caching. Key integration pieces are `BaseHelper`, `MCJITHelper`, `HelpingMemoryManager`, `MCJITObjectCache`, and `parseInputIR`; they let multiple modules cross-resolve symbols, optionally preload IR modules, and compile on demand, but the file still uses raw owning pointers, global mutable state, ad-hoc name legalization/cache file naming, and unsafe `static_cast`-based assignment handling.
