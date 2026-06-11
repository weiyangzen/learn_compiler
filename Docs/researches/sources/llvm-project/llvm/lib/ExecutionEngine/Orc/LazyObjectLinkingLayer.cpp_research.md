# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/LazyObjectLinkingLayer.cpp

Source group: `group-006335-7e775b2e22d8`
Grouped report: `Docs/researches/groups/group-006335-7e775b2e22d8_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/LazyObjectLinkingLayer.cpp`
Wraps an `ObjectLinkingLayer` to make callable object-file symbols lazy by renaming bodies and defining lazy reexports for the public names. The `RenamerPlugin` rewrites body symbols to `Name$orc_fnbody` before liveness pruning, `add` skips lazification when an initializer symbol is present, and otherwise swaps callable entries in the interface to alias the body symbol while defining lazy reexports for the original names. Integration role is object-file-level lazy compilation/linking; study the opt-out for initializer-bearing objects, since this preserves eager materialization when side effects are possible.
