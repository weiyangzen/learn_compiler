# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-eh-inlineasm.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-eh-inlineasm.cpp`
A narrow Windows x64 EH test ensuring inline asm emitted inside a catch funclet is bundled with the active `catchpad` token. The only substantive dependency is the `asm sideeffect "nop"` call; risk is missing funclet bundles on non-call instructions emitted inside handlers.
