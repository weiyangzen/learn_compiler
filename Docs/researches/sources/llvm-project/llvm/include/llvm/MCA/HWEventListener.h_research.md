# Research: sources/llvm-project/llvm/include/llvm/MCA/HWEventListener.h

Source group: `group-006223-605db496d27b`
Grouped report: `Docs/researches/groups/group-006223-605db496d27b_research.md`

## `sources/llvm-project/llvm/include/llvm/MCA/HWEventListener.h`
Purpose: defines the event/listener contract for llvm-mca pipeline simulation. Important symbols: `HWInstructionEvent` and its generic event enum, specialized issued/dispatched/retired event payloads, `HWStallEvent`, `HWPressureEvent`, and abstract `HWEventListener` callbacks such as `onEvent(...)`, `onCycleBegin/End`, buffer/resource notifications. Dependencies: `Instruction.h` for `InstRef`, `Support.h` for `ReleaseAtCycles`, `ArrayRef` for payload views. Integration role: stages and pipeline components emit these events; views derive from `HWEventListener` to observe simulation state. Risks/study notes: type is `unsigned`, so target-specific extensions are intentionally opaque; consumers must not assume only generic enum values.
