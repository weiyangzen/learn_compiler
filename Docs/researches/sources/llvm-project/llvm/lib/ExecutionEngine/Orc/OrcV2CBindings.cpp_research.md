# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/OrcV2CBindings.cpp

Source group: `group-006336-c53b5633a1e4`
Grouped report: `Docs/researches/groups/group-006336-c53b5633a1e4_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/OrcV2CBindings.cpp`
- Purpose: C API bindings for ORC v2 and LLJIT, including handle wrapping/unwrapping, enum/flag translation, custom materialization units/generators, lookup APIs, layer configuration, and LLJIT construction helpers.
- Important symbols/config: `DEFINE_SIMPLE_CONVERSION_FUNCTIONS`, `OrcCAPIMaterializationUnit`, `CAPIDefinitionGenerator`, translation helpers (`toJITSymbolFlags`, `fromJITSymbolFlags`, `toLookupKind`, `toSymbolLookupFlags`, etc.), and a large surface of `LLVMOrc*` exported functions.
- Dependencies: C headers (`llvm-c/Orc.h`, `llvm-c/LLJIT.h`, etc.), ORC C++ APIs, LLJIT, object layers, RTDyld layers, `SectionMemoryManager`, symbol pools, resource trackers, thread-safe IR wrappers.
- Integration role: stable bridge exposing major ORC session/JIT/layer/materialization operations to C callers and foreign-language bindings.
- Risks: lifetime transfer is delicate and mostly manual (`release`, `Retain`, `ResourceTrackerSP`, raw pointers in callbacks); several APIs depend on client callbacks obeying ownership/reset conventions; there is one clearly unreachable trailing `return nullptr;` after constructing an RTDyld layer creator path.
- Study notes: the file is mostly ownership and translation policy. Focus on wrapper classes plus `LLVMOrcMaterializationResponsibility*`, `LLVMOrcExecutionSessionLookup`, and LLJIT builder/object-layer creation functions to understand the binding contract.
