# Research: sources/linux/include/linux/rseq_types.h

## Purpose
This header defines internal per-task and per-mm data containers for restartable sequences and scheduler MM context IDs.

## Important APIs/Data Structures
`struct rseq_event` packs event bits, ABI version, and error state. `struct rseq_ids` caches CPU ID, MM CID, and node ID written to user space. `union rseq_slice_state`, `struct rseq_slice`, and `struct rseq_data` hold optional slice-extension and task rseq registration state. Under `CONFIG_SCHED_MM_CID`, `struct sched_mm_cid`, `struct mm_cid_pcpu`, and `struct mm_mm_cid` store per-task and per-mm CID allocation state.

## Control Flow
Scheduler and entry code update `rseq_event` flags when tasks switch CPUs, receive user IRQs, or need slow-path handling. Return-to-user code compares cached `rseq_ids` with current scheduler IDs and writes changes to user memory. MM-CID state tracks active users, per-CPU CIDs, and deferred mode changes through irq work and workqueue fields.

## Dependencies
The header depends on irq-work types, workqueue types, basic types, hlist nodes, mutexes, raw spinlocks, per-CPU storage, and cacheline alignment macros through included or surrounding scheduler/MM headers. Structures are mostly empty when `CONFIG_RSEQ` or `CONFIG_SCHED_MM_CID` are disabled.

## Integration Points
`struct task_struct` and `struct mm_struct` embed or reference these types. Scheduler, fork/exit, affinity, MM-CID allocation, and rseq entry code depend on their layout and packed event access.

## Risks
`rseq_event` relies on adjacent and aligned fields for efficient combined stores; layout changes can affect hot paths. ABI version is encoded in `has_rseq`, so masking must preserve version bits. MM-CID mode changes are concurrent with affinity and fork/exit paths and require the documented locks.

## Test/Build Signals
Compile with `CONFIG_RSEQ`, `CONFIG_RSEQ_SLICE_EXTENSION`, and `CONFIG_SCHED_MM_CID` permutations. Runtime signals include CPU migration ID updates, MM-CID allocation/convergence, fork/exit under shared MM, and slice-extension state transitions.
