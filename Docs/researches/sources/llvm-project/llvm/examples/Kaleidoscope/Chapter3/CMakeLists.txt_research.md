# Research: sources/llvm-project/llvm/examples/Kaleidoscope/Chapter3/CMakeLists.txt

Source group: `group-006144-14c274a340a4`
Grouped report: `Docs/researches/groups/group-006144-14c274a340a4_research.md`

## `sources/llvm-project/llvm/examples/Kaleidoscope/Chapter3/CMakeLists.txt`
Minimal build recipe for `Kaleidoscope-Ch3`. Link components are only `Core` and `Support`, reflecting the move from parsing-only to IR construction without JIT or optimization passes. Integration role: cleanly scopes the binary to just the LLVM IR APIs this chapter needs. Study note: absence of `ExecutionEngine`/`OrcJIT` makes this a pure IR-generation stage.
