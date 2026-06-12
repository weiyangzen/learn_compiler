# Research: sources/linux/include/linux/unwind_deferred_types.h

## Purpose
This header defines the data types backing deferred user-stack unwinding.

## Important APIs/Data Structures
`struct unwind_cache` stores completion state and variable entries. `union unwind_task_id` forms a 64-bit nonzero identifier from CPU and counter fields. `struct unwind_task_info` stores mask bits, cache, task work, and ID. `unwind_callback_t` and `struct unwind_work` describe deferred callbacks.

## Control Flow
The header itself has no functions. Its comments define ID generation semantics: per-CPU counters advance and the least significant bit remains set so zero can mean no ID.

## Dependencies
It includes `linux/types.h` and `linux/atomic.h`, and references list/task callback types supplied by including contexts.

## Integration Points
Task structures and deferred unwind APIs embed these types to coordinate asynchronous user stack collection.

## Risks
The ID contract must stay synchronized with the implementation. Flexible cache entries require correct allocation sizing and cache reset discipline.

## Test/Build Signals
Build signals come from task struct integration. Runtime signals include unique cookie generation, cache reuse behavior, and task-work cleanup tests.
