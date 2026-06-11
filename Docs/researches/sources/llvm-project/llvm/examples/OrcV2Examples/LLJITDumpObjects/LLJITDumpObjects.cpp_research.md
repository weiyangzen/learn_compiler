# Research: sources/llvm-project/llvm/examples/OrcV2Examples/LLJITDumpObjects/LLJITDumpObjects.cpp

Source group: `group-006146-8cc8f6059c61`
Grouped report: `Docs/researches/groups/group-006146-8cc8f6059c61_research.md`

## `sources/llvm-project/llvm/examples/OrcV2Examples/LLJITDumpObjects/LLJITDumpObjects.cpp`
Shows how to install `DumpObjects(DumpDir, DumpFileStem)` on `LLJIT`’s object transform layer, then JIT and call `add1`. Important configuration is the trio of CLI flags (`dump-jitted-objects`, `dump-dir`, `dump-file-stem`); integration is straightforward, with risks limited to filesystem/debug-output expectations rather than JIT semantics.
