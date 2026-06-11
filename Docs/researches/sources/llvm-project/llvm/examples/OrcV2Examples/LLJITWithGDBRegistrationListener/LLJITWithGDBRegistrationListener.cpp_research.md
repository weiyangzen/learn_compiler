# Research: sources/llvm-project/llvm/examples/OrcV2Examples/LLJITWithGDBRegistrationListener/LLJITWithGDBRegistrationListener.cpp

Source group: `group-006146-8cc8f6059c61`
Grouped report: `Docs/researches/groups/group-006146-8cc8f6059c61_research.md`

## `sources/llvm-project/llvm/examples/OrcV2Examples/LLJITWithGDBRegistrationListener/LLJITWithGDBRegistrationListener.cpp`
Creates LLJIT with a custom `RTDyldObjectLinkingLayer` that registers `JITEventListener::createGDBRegistrationListener()` and preserves all sections for debug info, then loads input IR files and runs a chosen entry symbol with `runAsMain`. This is an integration example for debugger visibility rather than code generation policy; risks are explicit platform sensitivity (Linux warning), runtime dependence on debug-info sections, and reliance on user-supplied IR files.
