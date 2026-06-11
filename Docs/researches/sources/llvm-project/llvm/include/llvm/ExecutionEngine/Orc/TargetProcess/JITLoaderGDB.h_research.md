# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/TargetProcess/JITLoaderGDB.h

Source group: `group-006193-18a95d7e13c3`
Grouped report: `Docs/researches/groups/group-006193-18a95d7e13c3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/TargetProcess/JITLoaderGDB.h`
Purpose: exposes the GDB JIT interface data structures and an allocation-action wrapper for debugger registration. Important symbols/config: `jit_actions_t`, `jit_code_entry`, `jit_descriptor`, and `llvm_orc_registerJITLoaderGDBAllocAction`. Dependencies/integration: tied to GDB’s `jit.h` ABI and ORC wrapper-function action execution. Risks/study notes: the file explicitly says the structs must stay in sync with GDB; any layout drift is an ABI break visible only at debugger integration time.
