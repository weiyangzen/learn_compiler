# Research: sources/llvm-project/llvm/include/llvm/CodeGen/RemoveLoadsIntoFakeUses.h

Source group: `group-006178-db9101afa833`
Grouped report: `Docs/researches/groups/group-006178-db9101afa833_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/RemoveLoadsIntoFakeUses.h`
Declares a machine pass that removes loads feeding fake uses. `RemoveLoadsIntoFakeUsesPass` requires `NoVRegs`, so it is a post-RA cleanup. Integration role: eliminates dead-ish load artifacts created for analysis/debugging/instrumentation-style fake uses. Study note: exact fake-use definition is not visible here; property requirement implies it operates on physical-register MIR only.
