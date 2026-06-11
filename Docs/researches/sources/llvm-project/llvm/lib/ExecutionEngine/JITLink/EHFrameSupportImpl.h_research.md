# Research: sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/EHFrameSupportImpl.h

Source group: `group-006331-acd7bed7c8be`
Grouped report: `Docs/researches/groups/group-006331-acd7bed7c8be_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/JITLink/EHFrameSupportImpl.h`
Declares the eh-frame support pass interfaces and internal parse structures. Important types are `EHFrameEdgeFixer`, its nested `AugmentationInfo`, `CIEInformation`, `EdgeTarget`, `BlockEdgesInfo`, and `ParseContext`, plus `EHFrameNullTerminator`. Integration role is to expose the pass contracts used by format/arch-specific JITLink pipelines while keeping the parsing model explicit. Study note: this header is the best map of the eh-frame algorithm’s data flow before reading the implementation.
