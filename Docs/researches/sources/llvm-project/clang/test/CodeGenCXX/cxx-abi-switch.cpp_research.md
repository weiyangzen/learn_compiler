# Research: sources/llvm-project/clang/test/CodeGenCXX/cxx-abi-switch.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/cxx-abi-switch.cpp`
Fuchsia-specific ABI override test: with `-fc++-abi=itanium`, ctors/dtors for `B` must use plain `void` signatures instead of Fuchsia’s default “return this” ABI. Key classes are `A` and `B`; the risk is explicit ABI selection not fully overriding target defaults.
