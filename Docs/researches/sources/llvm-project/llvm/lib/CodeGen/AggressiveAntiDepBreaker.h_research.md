# Research: sources/llvm-project/llvm/lib/CodeGen/AggressiveAntiDepBreaker.h

Source group: `group-006268-2def6c5f0b20`
Grouped report: `Docs/researches/groups/group-006268-2def6c5f0b20_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/AggressiveAntiDepBreaker.h`
Declares the anti-dep breaker API and its state model: `AggressiveAntiDepState` stores union-find-like register groups, per-register live-range indices, and operand references; `AggressiveAntiDepBreaker` subclasses `AntiDepBreaker` and exposes block lifecycle plus breaking logic. Integration role is the interface boundary used by post-register-allocation scheduling; study notes are that group `0` is the “non-renamable” sink group, vectors are indexed by `MCRegister::id()`, and the implementation uses raw `State` ownership rather than RAII.
