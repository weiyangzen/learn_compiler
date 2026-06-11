# Research: sources/llvm-project/llvm/examples/ParallelJIT/CMakeLists.txt

Source group: `group-006147-4f2014945120`
Grouped report: `Docs/researches/groups/group-006147-4f2014945120_research.md`

## `sources/llvm-project/llvm/examples/ParallelJIT/CMakeLists.txt`
Purpose: builds the older MCJIT-based threaded JIT example.
Important symbols/configuration: `LLVM_LINK_COMPONENTS` includes `Interpreter`, `MCJIT`, `nativecodegen`; `target_link_libraries(... ${LLVM_PTHREAD_LIB})`.
Dependencies: unlike ORCv2 samples this targets legacy `ExecutionEngine`/`MCJIT` plus pthreads.
Integration role: test/example for concurrent entry into the JIT runtime rather than Orc-based materialization features.
Risks: portability depends on pthread availability and `LLVM_PTHREAD_LIB`.
Study notes: useful contrast point against ORCv2 examples because it exercises thread-safety in the legacy engine stack.
