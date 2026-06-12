# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v10.c

## Purpose
This file implements MQD manager operations for GFX10 compute and SDMA queues. It programs v10 compute MQDs, supports CWSR/debugger wave-state metadata, handles HIQ destruction through amdgpu unmap, and provides checkpoint/restore for CP and SDMA queues.

## Important APIs/Data Structures
The exported initializer is `mqd_manager_init_v10`. Important operations include `allocate_mqd`, `init_mqd`, `load_mqd`, `update_mqd`, `get_wave_state`, `checkpoint_mqd`, `restore_mqd`, `init_mqd_hiq`, `destroy_hiq_mqd`, `init_mqd_sdma`, and SDMA checkpoint/restore. Data structures are `struct v10_compute_mqd`, `struct v10_sdma_mqd`, and `struct kfd_context_save_area_header`.

## Control Flow
Compute MQD initialization zeroes the descriptor, sets header, static CU masks, persistent state, PQ defaults, MQD base, quantum, debugger scheduler bit, AQL control, and CWSR save-area fields when enabled. Update recalculates queue size, PQ base, read/write pointer poll addresses, doorbell offset, IB and EOP controls, VMID, AQL slot-based write-pointer behavior, CU masks, priority, and active state. `get_wave_state` reports control-stack and wave-state sizes/offsets to userspace without copying the stack because it is already in the user context area. HIQ initialization adds privileged/KMD bits; HIQ destroy calls `amdgpu_amdkfd_unmap_hiq`. SDMA update programs RB control, base, rptr, doorbell, engine/queue IDs, and a dummy register.

## Dependencies
The file depends on v10 structure definitions, GC 10.1 masks/offsets, generic MQD helpers, Linux uaccess, and amdgpu KFD callbacks for HQD load/unmap/free/destroy.

## Integration Points
DQM obtains per-type managers from `mqd_manager_init_v10`. User CP queues, HIQ kernel queues, DIQ queues, SDMA queues, debugger wave-state retrieval, and CRIU checkpoint/restore all use these function pointers.

## Risks
Queue-size calculations use `ffs(queue_size / sizeof(unsigned int)) - 2`; invalid non-power-of-two sizes can misprogram PQ/EOP controls. CWSR fields must match user-allocated save areas. Restored MQDs must rebase doorbell offsets. HIQ destroy depends on a valid doorbell offset extracted from MQD state. CU-mask mapping is limited to four SE mask fields in this generation implementation.

## Test/Build Signals
Build requires GFX10 masks and v10 structure definitions. Runtime signals include successful CP/HIQ/SDMA queue lifecycle, debugger wave-state header correctness, CWSR context save/restore operation, AQL queue progress, SDMA queue context switching, and correct HIQ unmap during teardown.
