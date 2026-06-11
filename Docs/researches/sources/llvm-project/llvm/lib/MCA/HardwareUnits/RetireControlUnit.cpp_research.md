# Research: sources/llvm-project/llvm/lib/MCA/HardwareUnits/RetireControlUnit.cpp

Source group: `group-006364-e5544c64c505`
Grouped report: `Docs/researches/groups/group-006364-e5544c64c505_research.md`

## `sources/llvm-project/llvm/lib/MCA/HardwareUnits/RetireControlUnit.cpp`
- Purpose: simulates reorder-buffer style retirement for out-of-order cores.
- Important symbols: constructor pulls ROB size and max retire width from `MCExtraProcessorInfo`; `dispatch` reserves slots and returns a token; `onInstructionExecuted` marks tokens complete; `consumeCurrentToken` retires and frees slots.
- Dependencies/integration: used by `DispatchStage` to allocate ROB space and by `RetireStage` to retire executed instructions in order.
- Risks/study notes: queue is a circular buffer sized at `2 * NumROBEntries`; `NumSlots` uses normalized micro-op count, so multi-uop instructions can consume multiple queue entries. In-order processors are rejected by assertion.
