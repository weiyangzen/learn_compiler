# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager.c

## Purpose
This file implements common MQD manager helpers shared by ASIC-specific MQD managers. It covers priority mapping, HIQ/SDMA MQD allocation from shared buffers, CU-mask distribution, generic KIQ/HQD load/destroy/free/is-occupied wrappers, SDMA wrappers, HIQ XCC MQD address calculation, stride helpers, and preemption failure reporting.

## Important APIs/Data Structures
Public definitions include `pipe_priority_map`, `allocate_hiq_mqd`, `allocate_sdma_mqd`, `free_mqd_hiq_sdma`, `mqd_symmetrically_map_cu_mask`, `kfd_hiq_load_mqd_kiq`, `kfd_destroy_mqd_cp`, `kfd_free_mqd_cp`, `kfd_is_occupied_cp`, `kfd_load_mqd_sdma`, `kfd_destroy_mqd_sdma`, `kfd_is_occupied_sdma`, `kfd_hiq_mqd_stride`, `kfd_get_hiq_xcc_mqd`, `kfd_mqd_stride`, and `kfd_check_hiq_mqd_doorbell_id`.

## Control Flow
HIQ allocation returns a lightweight `kfd_mem_obj` pointing at the DQM-owned shared HIQ/SDMA MQD block. SDMA allocation computes an offset after all HIQ XCC MQDs and into the SDMA queue slot. CU-mask mapping counts active CUs per shader engine/shader array, handles WGP mode and multi-XCC interleaving, validates static array bounds, clears output SE masks, and maps user CU bits symmetrically across SE/SH locations. Wrapper functions delegate to `kfd2kgd` hardware callbacks. Stride selection aligns MQDs for GFX11 and newer. Preemption failure reporting logs doorbell IDs, including XCC instance context when present.

## Dependencies
The file depends on `kfd_mqd_manager.h`, `amdgpu_amdkfd.h`, `kfd_device_queue_manager.h`, amdgpu CU topology data, KFD node/XCC masks, and the `kfd2kgd` callback table.

## Integration Points
All ASIC-specific MQD managers call these helpers when populating `struct mqd_manager` operations. DQM owns the shared HIQ/SDMA MQD backing store. Hardware queue load/destroy/is-occupied operations cross into amdgpu through `kfd2kgd`.

## Risks
CU-mask distribution is topology-sensitive and must not exceed `KFD_MAX_NUM_SE` or `KFD_MAX_NUM_SH_PER_SE`; exceeding bounds returns with no enabled CUs, likely hanging queues. SDMA MQD offsets depend on HIQ MQD stride and number of XCCs. `kfd_free_mqd_cp` chooses between amdgpu kernel memory and GTT sub-allocation based on `mqd_mem_obj->mem`, so incorrect allocation metadata can free through the wrong path.

## Test/Build Signals
Build signals include all generation managers linking against these helpers. Runtime validation should cover CU-mask programming across disabled CUs, WGP mode, multi-XCC masks, HIQ and SDMA MQD placement, HQD load/destroy wrappers, and preemption-failure logs with correct doorbell IDs.
