# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/CMakeLists.txt

Source group: `group-006333-b422aeded87a`
Grouped report: `Docs/researches/groups/group-006333-b422aeded87a_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/CMakeLists.txt`
Defines the `LLVMOrcJIT` component, listing a large set of Orc sources, optional `atomic`/`rt` link libs based on configuration, additional header roots, and required LLVM link components plus private target libraries. Integration role is the build aggregation point for the Orc JIT stack, JITLink-based linking, runtime support, and related plugins/layers. Risks/study notes: platform-sensitive library selection (`atomic`, `rt`) is visible here, and the large source list signals that many capabilities are compiled into one component rather than split into finer-grained libraries.
