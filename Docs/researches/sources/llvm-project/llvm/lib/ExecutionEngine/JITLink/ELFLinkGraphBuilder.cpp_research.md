# Research: sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/ELFLinkGraphBuilder.cpp

Source group: `group-006331-acd7bed7c8be`
Grouped report: `Docs/researches/groups/group-006331-acd7bed7c8be_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/ELFLinkGraphBuilder.cpp`
Tiny implementation file for ELF generic builder shared state. It defines `ELFLinkGraphBuilderBase::CommonSectionName` as `.common`, builds the static DWARF section-name table from `Dwarf.def`, and provides a defaulted destructor. Integration role is low-level support data for ELF graph builders elsewhere. Study note: even though small, it shows the ELF builder layer standardizes DWARF section recognition through generated names rather than hardcoded per-pass lists.
