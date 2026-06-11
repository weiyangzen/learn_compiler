# Research: sources/llvm-project/llvm/examples/OrcV2Examples/OrcV2CBindingsIRTransforms/CMakeLists.txt

Source group: `group-006147-4f2014945120`
Grouped report: `Docs/researches/groups/group-006147-4f2014945120_research.md`

## `sources/llvm-project/llvm/examples/OrcV2Examples/OrcV2CBindingsIRTransforms/CMakeLists.txt`
Purpose: builds the IR-transform ORCv2 C example.
Important symbols/configuration: same base link set plus `Passes`, required for `llvm-c/Transforms/PassBuilder.h` and `LLVMRunPasses`.
Dependencies: extends basic ORCv2 config with pass pipeline support.
Integration role: marks the build-time shift from plain JIT execution to JIT-time optimization/transformation.
Risks: if pass-builder APIs move, this is the first config that must change.
Study notes: `Passes` is the only notable delta from the simpler examples.
