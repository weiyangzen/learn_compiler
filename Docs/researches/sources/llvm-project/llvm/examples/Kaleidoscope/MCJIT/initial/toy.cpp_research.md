# Research: sources/llvm-project/llvm/examples/Kaleidoscope/MCJIT/initial/toy.cpp

Source group: `group-006146-8cc8f6059c61`
Grouped report: `Docs/researches/groups/group-006146-8cc8f6059c61_research.md`

## `sources/llvm-project/llvm/examples/Kaleidoscope/MCJIT/initial/toy.cpp`
Early MCJIT tutorial version of the same language pipeline, with `MCJITHelper` managing one open module plus a list of finalized `ExecutionEngine`s, and codegen driven by global `Builder`, `NamedValues`, and `BinopPrecedence`. It demonstrates cross-module prototype synthesis via `HelpingMemoryManager`, but lacks the later CLI/object-cache/IR-loading features and shows visible rough edges: manual lifetime management, a `main` tail calling `TheHelper->print(errs())` even though only `dump()` exists here, and a duplicate-function path that mixes sanitized and unsanitized names.
