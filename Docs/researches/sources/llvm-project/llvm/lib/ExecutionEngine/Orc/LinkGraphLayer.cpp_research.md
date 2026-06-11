# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/LinkGraphLayer.cpp

Source group: `group-006335-7e775b2e22d8`
Grouped report: `Docs/researches/groups/group-006335-7e775b2e22d8_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/LinkGraphLayer.cpp`
Provides the `LinkGraph`-native layer interface and symbol-flag extraction for graph-based materialization. `getInterface` walks defined/absolute non-local symbols to build `MaterializationUnit::Interface`, synthesizes an init symbol when ELF/Mach-O initializer sections are present, `getJITSymbolFlagsForSymbol` maps JITLink linkage/scope/callability into ORC flags, and `LinkGraphMaterializationUnit::discard` weakens discarded weak definitions by making them external. Integration role is the graph analogue of `Layer.cpp`; study initializer detection and symbol-scope mapping here because platform plugins and higher layers rely on those exact ORC flag semantics.
