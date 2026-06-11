# Research: sources/llvm-project/llvm/examples/OrcV2Examples/OrcV2CBindingsBasicUsage/CMakeLists.txt

Source group: `group-006147-4f2014945120`
Grouped report: `Docs/researches/groups/group-006147-4f2014945120_research.md`

## `sources/llvm-project/llvm/examples/OrcV2Examples/OrcV2CBindingsBasicUsage/CMakeLists.txt`
Purpose: builds the baseline ORCv2 C bindings example.
Important symbols/configuration: `LLVM_LINK_COMPONENTS` includes `Core`, `ExecutionEngine`, `IRReader`, `JITLink`, `MC`, `OrcJIT`, `Support`, `Target`, `nativecodegen`; `add_llvm_example(OrcV2CBindingsBasicUsage ...)`.
Dependencies: links enough LLVM subsystems for LLJIT plus native code generation.
Integration role: minimal build recipe other ORCv2 example CMake files largely mirror.
Risks: component list is broad for the tiny sample; if LLVM component naming changes, example build breaks.
Study notes: this file defines the canonical dependency footprint for the simpler C-API JIT samples.
