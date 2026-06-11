# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-eh-cleanups.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-eh-cleanups.cpp`
Large 32-bit Windows EH cleanup test verifying temporary destruction, stack restoration, conditional/deactivated cleanups, virtual-base destructor unwind paths, lifetime markers, noexcept-false destructors, and several crash regressions. Symbols `A`, `getA`, `TakesTwo`, `TakeRef`, `CouldThrow`, and multiple namespaces probe cleanup state machines in generated IR; this file is high-value for studying Clang’s cleanup activation model and high-risk because many cases mix `inalloca`, EH funclets, and partial construction.
