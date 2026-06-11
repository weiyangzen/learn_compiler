# Research: sources/llvm-project/llvm/lib/MCA/Stages/DispatchStage.cpp

Source group: `group-006364-e5544c64c505`
Grouped report: `Docs/researches/groups/group-006364-e5544c64c505_research.md`

## `sources/llvm-project/llvm/lib/MCA/Stages/DispatchStage.cpp`
- Purpose: models out-of-order dispatch/rename, including PRF allocation, ROB allocation, dependency registration, and dispatch-width grouping.
- Important symbols: `checkPRF`, `checkRCU`, `canDispatch`, `dispatch`, `cycleStart`, `isAvailable`.
- Dependencies/integration: uses `RegisterFile`, `RetireControlUnit`, `MCSubtargetInfo`; hands instructions to the scheduler/execute stage after creating reads/writes and possibly eliminating optimizable moves.
- Risks/study notes: large multi-uop instructions can span cycles via `CarryOver`. Eliminated moves skip read dependency setup but still affect write mappings. Dispatch-group boundaries honor `BeginGroup`/`EndGroup` and dispatch width.
