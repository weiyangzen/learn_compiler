# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_mes.h

## Purpose
`amdgpu_mes.h` defines the MES scheduler state, queue/gang/process command structures, firmware operation callback table, priority/pipe constants, and locking helpers. It is the central contract between common AMDGPU MES code, ASIC-specific MES implementations, queue-management users, and KFD/MMU-notifier paths.

## Important APIs/Data Structures
- Constants define max GFX/compute/SDMA pipes, MES version bitfields, scratch size, invalid doorbell marker, process/gang context sizes, and pipe IDs.
- `struct amdgpu_mes` stores firmware versions, rings, BOs, IRQs, VMID/HQD masks, doorbells, writeback slots, event log, function table, hung queue arrays, and cooperative-dispatch state.
- `struct amdgpu_mes_gang`, `amdgpu_mes_queue`, and property structs represent process scheduling groups and queues.
- Input structs model firmware commands: add/remove queue, map/unmap legacy queue, suspend/resume gang, reset queue, detect/reset hung queue, invalidate TLBs, and misc ops.
- `struct amdgpu_mes_funcs` is the firmware backend callback table.
- `amdgpu_mes_lock()` and `amdgpu_mes_unlock()` wrap a mutex with `memalloc_noreclaim_save/restore`.

## Control Flow
Callers prepare a command-specific input structure and pass it through a function pointer in `amdgpu_mes_funcs`, normally under the MES lock. The lock helper prevents reclaim recursion while MES operations are used from MMU notifier paths and documents the requirement to avoid taking unrelated locks under MES.

## Dependencies
It includes AMDGPU IRQ, KFD interface, GFX, doorbell, and Linux scheduler/mm headers. It relies on AMDGPU ring/BO/firmware/device types and DRM/KFD queue concepts.

## Integration Points
The header connects MES to KFD process eviction, user queues, legacy ring mapping, firmware loading, debugger setup, reset handling, HDP flush, doorbell allocation, XCC indexing, and scheduler queue IDs. The `MES_PIPE_INST()` macro maps XCC/pipe pairs into per-instance arrays.

## Risks
The lock contract is nontrivial and easy to violate if new code takes reservation or other reclaim-sensitive locks under MES. Array sizes depend on `AMDGPU_MAX_GC_INSTANCES` and fixed max pipe constants. Command structs are firmware ABI-like contracts and must stay synchronized with MES firmware expectations. The header contains duplicate definitions of `AMDGPU_FENCE_MES_QUEUE_FLAG` and `AMDGPU_FENCE_MES_QUEUE_ID_MASK` in the related context header, so consistency matters.

## Test/Build Signals
Builds catch callback signature and struct field drift. Runtime coverage should stress queue add/remove, MMU notifier eviction, suspend/resume all, hung queue detection, debugger misc ops, multi-XCC indexing, and no-reclaim lock behavior under memory pressure.
