# Research: sources/llvm-project/llvm/include/llvm/MCA/HardwareUnits/RetireControlUnit.h

Source group: `group-006223-605db496d27b`
Grouped report: `Docs/researches/groups/group-006223-605db496d27b_research.md`

## `sources/llvm-project/llvm/include/llvm/MCA/HardwareUnits/RetireControlUnit.h`
Purpose: simulates reorder-buffer style retirement in program order. Important symbols: `RUToken` carries `InstRef`, reserved ROB slots, and execution-complete bit; `dispatch`, `getCurrentToken`, `consumeCurrentToken`, `onInstructionExecuted`, and queue/slot accounting fields (`AvailableEntries`, `MaxRetirePerCycle`). Dependencies: `MCSchedModel`, `Instruction.h`, `HardwareUnit`. Integration role: dispatch stage reserves ROB entries here; execute stage marks tokens executed; retire stage drains ready tokens and frees architectural resources. Risks/study notes: micro-op count is normalized to at least one and capped to ROB size, so very large or zero-uop instructions are approximated.
