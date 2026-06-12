# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_vi.c

## Purpose
This file implements the VI/GFX8 memory queue descriptor manager for KFD queues. It knows how to allocate, initialize, update, load, checkpoint, restore, and debug-dump VI CP/HIQ/DIQ MQDs and SDMA MQDs. It is the ASIC-specific bridge between generic KFD queue properties and the register-layout blobs consumed by HQD load/unload paths.

## Important APIs/Data Structures
- `mqd_manager_init_vi()` allocates and populates a `struct mqd_manager` vtable for `KFD_MQD_TYPE_CP`, `KFD_MQD_TYPE_HIQ`, `KFD_MQD_TYPE_DIQ`, and `KFD_MQD_TYPE_SDMA`.
- `struct vi_mqd` and `struct vi_sdma_mqd` are the hardware-facing descriptor layouts included through `vi_structs.h`.
- `init_mqd()`, `__update_mqd()`, and `load_mqd()` handle regular compute MQDs. `init_mqd_hiq()` adds privileged/KMD queue bits for HIQ/DIQ.
- `init_mqd_sdma()` and `update_mqd_sdma()` handle SDMA queue descriptors.
- `checkpoint_mqd()`, `restore_mqd()`, `checkpoint_mqd_sdma()`, and `restore_mqd_sdma()` provide CRIU snapshot/restore support.
- `get_wave_state()` and `get_checkpoint_info()` expose GFX8 CWSR state sizing semantics.

## Control Flow
Initialization starts in `mqd_manager_init_vi()`, which selects vtable functions and MQD sizes by MQD type. Queue creation then allocates an MQD object with either generic GTT suballocation helpers or HIQ/SDMA helper allocation, calls `init_mqd*()`, and immediately calls `update_mqd*()` to fill queue-dependent fields.

For CP queues, `init_mqd()` writes static defaults: MQD header, static thread masks, persistent preload state, MQD base address, quantum, EOP fetcher setup, optional trap handler addresses, and optional CWSR save/restore base and sizes. `__update_mqd()` fills ring base, read/write pointer report/poll addresses, doorbell offset, EOP ring, VMID, AQL-specific slot-based write-pointer behavior, CU masks, and priority. `load_mqd()` passes the descriptor to `kfd2kgd->hqd_load()` with AQL write-pointer scaling.

For SDMA queues, update fills ring control, VMID, read pointer writeback address, doorbell, virtual address, and SDMA engine/queue IDs. Restore paths copy saved descriptors, rewrite doorbell fields for the new process doorbell allocation, and force queue properties inactive until remapped.

## Dependencies
This file depends on `kfd_priv.h` for KFD queue/process/device types, `kfd_mqd_manager.h` for common MQD helper APIs, `vi_structs.h` for descriptor layouts, and GFX8/OSS bit masks for register field encodings. Runtime hardware calls come through `mm->dev->kfd2kgd`, especially `hqd_load`, and memory allocation uses KFD GTT suballocator helpers.

## Integration Points
Device queue managers call the returned `mqd_manager` vtable when creating, updating, loading, destroying, checkpointing, and restoring queues. Process queue restore uses the checkpoint/restore callbacks through DQM operations. Debugfs uses `debugfs_show_mqd*()` to dump raw descriptors. Packet-manager runlists later reference `queue->gart_mqd_addr`, which is produced during MQD initialization.

## Risks
Descriptor fields are hardware ABI: bit shifts, queue-size logarithms, and address shifts must exactly match VI CP/SDMA expectations. `order_base_2()` assumes queue and EOP sizes are valid powers or acceptable hardware encodings. Restore deliberately trusts saved MQD contents except for doorbell rewrites, so CRIU callers must be capability-gated elsewhere. The GFX8 control stack is considered user-visible through the context save area, so copying behavior differs from later ASICs. Incorrect CU mask symmetry or WGP assumptions outside this file can silently reduce scheduling capacity.

## Test/Build Signals
Build coverage requires `CONFIG_HSA_AMD`/amdkfd compilation for VI-era ASIC support and access to the included register headers. Runtime validation signals include successful compute, HIQ/DIQ, and SDMA queue creation on GFX8 devices, DQM queue update/load success, debugfs MQD dumps with expected descriptor sizes, CRIU checkpoint/restore of compute and SDMA queues, and CWSR wave-state queries returning consistent used-size fields.
