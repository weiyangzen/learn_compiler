# Research: sources/llvm-project/llvm/examples/OrcV2Examples/LLJITWithCustomObjectLinkingLayer/LLJITWithCustomObjectLinkingLayer.cpp

Source group: `group-006146-8cc8f6059c61`
Grouped report: `Docs/researches/groups/group-006146-8cc8f6059c61_research.md`

## `sources/llvm-project/llvm/examples/OrcV2Examples/LLJITWithCustomObjectLinkingLayer/LLJITWithCustomObjectLinkingLayer.cpp`
Configures `LLJITBuilder` with a custom `setObjectLinkingLayerCreator` that returns an `ObjectLinkingLayer` backed by JITLink, after detecting the host and forcing `CodeModel::Small`. It integrates cleanly with the shared `Add1Example`; the main study point is builder customization, and the main risk is that custom layer choices can become platform/relocation-model sensitive.
