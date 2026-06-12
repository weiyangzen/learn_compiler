# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/engine/fifo/runl.h

## Purpose
Defines the private runlist and FIFO-engine data structures and callback interfaces used by shared and generation-specific FIFO code.

## Important APIs/Data Structures
`struct nvkm_engn` wraps a hardware engine visible to FIFO, including its function table, runlist, engine pointer, FIFO engine ID, MMU fault ID, RM descriptor fields, and list node. `struct nvkm_engn_func` includes optional callbacks for nonstall, channel switch state, context ID lookup, MMU fault trigger checks, engine context construction/binding, and RAMHT add/delete. `struct nvkm_runl` tracks one hardware runlist, its `nvkm_runl_func`, runqueue pointers, interrupt state, channel/group ID allocators, active channel groups, scheduling counters, runlist memory, mutex, work item, and recovery atomics. `struct nvkm_runl_func` defines generation-specific update/insert/commit/wait/block/allow/preempt behavior.

## Control Flow
The header does not execute code. It defines macros for iterating runlists, engines, and channel groups, plus logging helpers. Source files use these macros to traverse active runlists and dispatch to function-table callbacks.

## Dependencies
Includes `core/intr.h` and forward-declares channel, group, context, object, memory, and VCTX types. It depends on list, atomic, mutex, and workqueue facilities through included NVKM/kernel headers elsewhere.

## Integration Points
Used by `runl.c`, runlist-aware FIFO generation files such as `nv50.c` and `tu102.c`, user channel/group creation, and engine interrupt/recovery paths. The macros make `nvkm_runl` the common scheduling container across old and new FIFO implementations.

## Risks
Callback contracts are implicit: a runlist function table must provide the callbacks expected by the caller generation. `runq[2]` limits the statically embedded runqueue slots visible here, so code assumes at most two runqueues for this representation. Iterator macros require list integrity and correct object lifetime.

## Test/Build Signals
Build coverage comes from every FIFO file including this header and initializing the structures. Runtime signals include correct logging prefixes, valid list traversal, and runlist callbacks called only when supplied by the active generation.
