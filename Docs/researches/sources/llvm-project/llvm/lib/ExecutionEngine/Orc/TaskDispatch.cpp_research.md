# Research: sources/llvm-project/llvm/lib/ExecutionEngine/Orc/TaskDispatch.cpp

Source group: `group-006337-b8dda52874ca`
Grouped report: `Docs/researches/groups/group-006337-b8dda52874ca_research.md`

## `sources/llvm-project/llvm/lib/ExecutionEngine/Orc/TaskDispatch.cpp`
Purpose: task-dispatch utilities for ORC, including synchronous and thread-pool dispatchers. Important symbols are RTTI anchors for `Task`, `GenericNamedTask`, `IdleTask`; `InPlaceTaskDispatcher`; and `DynamicThreadPoolTaskDispatcher`, which separates normal, materialization, and idle work with queueing limits and shutdown coordination. Dependencies include ORC task types, LLVM thread-enable config, and `MaterializationTask` RTTI. Risks/study notes: thread-pool work is detached, so shutdown correctness depends entirely on `Outstanding` tracking; materialization throttling and idle-task scheduling are policy-sensitive.
