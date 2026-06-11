# Research: sources/llvm-project/llvm/examples/OrcV2Examples/LLJITWithThinLTOSummaries/CMakeLists.txt

Source group: `group-006146-8cc8f6059c61`
Grouped report: `Docs/researches/groups/group-006146-8cc8f6059c61_research.md`

## `sources/llvm-project/llvm/examples/OrcV2Examples/LLJITWithThinLTOSummaries/CMakeLists.txt`
Build recipe for the ThinLTO-summary-driven LLJIT example. The `BitReader` dependency is the important signal: this example consumes summary/index bitcode rather than plain IR alone.
