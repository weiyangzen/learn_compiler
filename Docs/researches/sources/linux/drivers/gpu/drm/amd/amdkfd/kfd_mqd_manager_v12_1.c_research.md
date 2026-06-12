# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v12_1.c

## Purpose
This file implements MQD manager operations for GFX12.1 devices, including multi-XCC compute MQD layout and load/destroy handling. It extends v12 behavior with GFX12.1 CU-mask mapping, metadata queue programming, per-XCC CWSR address adjustment, logical XCC rotation, and GFX12.1 SDMA register masks.

## Important APIs/Data Structures
The exported initializer is `mqd_manager_init_v12_1`. Key functions include `mqd_symmetrically_map_cu_mask_v12_1`, `allocate_mqd`, `init_mqd`, `update_mqd`, `init_mqd_v12_1`, `update_mqd_v12_1`, `load_mqd_v12_1`, `destroy_mqd_v12_1`, `get_wave_state_v12_1`, `init_mqd_sdma`, and `update_mqd_sdma`. Data structures are `struct v12_1_compute_mqd`, `struct v12_sdma_mqd`, and `struct mqd_user_context_save_area_header`.

## Control Flow
Compute MQD allocation multiplies aligned MQD size by `NUM_XCC` for compute queues. Base init programs one v12.1 MQD with header, CU masks, persistent state, MQD base, quantum, debugger/atomics bits, AQL, CWSR, and common queue fields. `init_mqd_v12_1` iterates over XCC instances, initializes a per-XCC MQD view, sets stride, adjusts CWSR base per XCC, assigns logical XCC/chunk fields for AQL queues, and stores XCC0 as the primary MQD pointer. `update_mqd_v12_1` updates every XCC MQD and applies per-instance CU masks. Load and destroy iterate over `xcc_mask` and call KGD HQD operations per XCC. Wave-state retrieval writes per-XCC headers into offset user control-stack regions while returning XCC0 sizes to the caller.

## Dependencies
The file depends on v12 structures, GC 12.1 masks, generic MQD helpers, KFD DQM state for `current_logical_xcc_start`, amdgpu atomics support checks, and KFD-to-KGD HQD callbacks.

## Integration Points
GFX12.1 DQM uses these managers for compute, HIQ, DIQ, and SDMA queues. Multi-XCC CP queues depend on DQM logical XCC assignment and `xcc_mask`. Metadata queue programming integrates with user allocations where metadata follows the main ring. Debugger wave-state paths must understand per-XCC user context areas.

## Risks
Multi-XCC pointer arithmetic uses byte offsets on `void *` as supported by the kernel compiler; stride mistakes corrupt adjacent MQDs. The custom CU-mask mapper assumes a 2x2 SE/SH topology array and special handling for CU 8, so topology changes require review. Metadata queues are enabled only when size is exactly four times the main queue size; invalid sizes are ignored after a warning. `check_preemption_failed` currently returns false, so HIQ preemption failure diagnostics are weaker than older generations.

## Test/Build Signals
Runtime validation should cover multi-XCC compute queue load/destroy, AQL logical XCC rotation, PM4 target XCC selection, metadata queue fetcher enablement, per-XCC CWSR wave-state headers, SDMA queue setup, and invalid metadata size warnings. Build coverage requires GC 12.1 mask definitions and v12.1 compute MQD structure fields.
