# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/TargetProcess/RegisterEHFrames.h

Source group: `group-006193-18a95d7e13c3`
Grouped report: `Docs/researches/groups/group-006193-18a95d7e13c3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/TargetProcess/RegisterEHFrames.h`
Purpose: declares APIs and wrapper actions to register/deregister EH-frame sections with libunwind in-process. Important symbols/config: `registerEHFrameSection`, `deregisterEHFrameSection`, and the two `llvm_orc_*AllocAction` wrappers. Dependencies/integration: used by memory finalization and unwind-registration plugins to make JIT code unwindable. Risks/study notes: comments say this should move to the ORC runtime eventually; platform/libunwind availability and exact EH-frame section boundaries are the important operational constraints.
