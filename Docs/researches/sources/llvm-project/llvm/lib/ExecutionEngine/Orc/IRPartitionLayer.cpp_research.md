# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/IRPartitionLayer.cpp

Source group: `group-006335-7e775b2e22d8`
Grouped report: `Docs/researches/groups/group-006335-7e775b2e22d8_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/IRPartitionLayer.cpp`
Adds lazy/partitioned IR materialization by splitting a source module into extracted submodules and requeuing the remainder through replacement materialization units. Core logic lives in `extractSubModule`, `PartitioningIRMaterializationUnit`, `emitPartition`, `expandPartition`, and the preset partition policies `compileRequested` / `compileWholeModule`; aliases are normalized, global-variable partitions are widened to all globals, and extracted submodule names are derived from hashed global names. Integration role is front-end support for compile-on-demand; risks are complexity around symbol promotion/replacement and the fact that partition callbacks run with the module/context lock, so expensive or side-effectful policies would have outsized impact.
