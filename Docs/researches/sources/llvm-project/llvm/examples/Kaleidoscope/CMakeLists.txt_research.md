# Research: sources/llvm-project/llvm/examples/Kaleidoscope/CMakeLists.txt

Source group: `group-006144-14c274a340a4`
Grouped report: `Docs/researches/groups/group-006144-14c274a340a4_research.md`

## `sources/llvm-project/llvm/examples/Kaleidoscope/CMakeLists.txt`
Top-level example aggregator for the Kaleidoscope tutorial tree. It creates a phony `Kaleidoscope` target, defines `add_kaleidoscope_chapter` as a wrapper around `add_llvm_example(... EXPORT_SYMBOLS ...)`, and adds subdirectories for `BuildingAJIT` plus Chapters 2 through 9. Integration role: centralizes example registration and keeps chapter binaries grouped under `LLVM/Examples`. Study note: `EXPORT_SYMBOLS` matters for JIT tutorials that need host functions visible to generated code.
