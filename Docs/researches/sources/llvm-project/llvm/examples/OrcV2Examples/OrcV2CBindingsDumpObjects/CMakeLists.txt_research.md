# Research: sources/llvm-project/llvm/examples/OrcV2Examples/OrcV2CBindingsDumpObjects/CMakeLists.txt

Source group: `group-006147-4f2014945120`
Grouped report: `Docs/researches/groups/group-006147-4f2014945120_research.md`

## `sources/llvm-project/llvm/examples/OrcV2Examples/OrcV2CBindingsDumpObjects/CMakeLists.txt`
Purpose: builds the object-dumping ORCv2 C example.
Important symbols/configuration: same `LLVM_LINK_COMPONENTS` set as `BasicUsage`; target name `OrcV2CBindingsDumpObjects`.
Dependencies: adds no extra build-time components beyond the core ORCv2 stack.
Integration role: shows that object-dump support is exposed through existing OrcJIT components, not a separate library.
Risks: none beyond normal component-coupling.
Study notes: compare directly with `BasicUsage` CMake since the interesting differences are in runtime API use, not build config.
