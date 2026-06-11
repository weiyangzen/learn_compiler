# Research: sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/TaskDispatch.h

Source group: `group-006193-18a95d7e13c3`
Grouped report: `Docs/researches/groups/group-006193-18a95d7e13c3_research.md`

## `sources/llvm-project/llvm/include/llvm/ExecutionEngine/Orc/TaskDispatch.h`
Purpose: defines ORC task abstractions and dispatcher implementations for synchronous or threaded execution. Important symbols/config: `Task`, `GenericNamedTask`, `IdleTask`, `TaskDispatcher`, `InPlaceTaskDispatcher`, and `DynamicThreadPoolTaskDispatcher` with separate materialization/idle queues. Dependencies/integration: this is the scheduling substrate used by `ExecutionSession` and other asynchronous ORC services. Risks/study notes: the threaded dispatcher enforces separate policy for materialization vs idle work; understanding `canRunMaterializationTaskNow` and shutdown/outstanding-task accounting is important for avoiding deadlocks or starvation.
