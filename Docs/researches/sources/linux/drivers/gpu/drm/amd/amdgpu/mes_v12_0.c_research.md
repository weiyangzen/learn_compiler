# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mes_v12_0.c

## Purpose
This file implements the MES v12.0 AMDGPU IP block. It handles scheduler and KIQ MES rings, optional unified MES mode, GC 12 firmware loading, queue management packets, hardware resource programming, unmapped doorbell handling, aggregated doorbells, queue resets, and PASID TLB invalidation through MES.

## Important APIs/data structures
The exported descriptor is `mes_v12_0_ip_block`. `mes_v12_0_funcs` implements the MES operations table with queue add/remove, legacy map/unmap, gang suspend/resume, misc ops, queue reset, PASID TLB invalidation, and hung queue detect/reset. Ring callbacks are in `mes_v12_0_ring_funcs`. Important structures include `MESAPI_*` packet unions from `mes_v12_api_def.h`, `v12_compute_mqd`, `amdgpu_mes`, `amdgpu_ring`, MES pipe indices, and `mes_inv_tlbs_pasid_input`.

## Control flow
`early_init` sets hung-queue DB array metadata and initializes microcode for both MES pipes. `sw_init` installs callbacks, enables legacy queue mapping, sizes the event log based on `enable_uni_mes`, initializes common MES resources, allocates per-pipe EOP/MQD resources, initializes either real MES rings or the legacy KIQ ring, and allocates per-pipe `resource_1` BOs. Hardware init enables unmapped doorbell handling, initializes the scheduler queue, sends hardware-resource packets, initializes aggregated doorbells, queries scheduler status, updates isolation policy, and marks MES ready. KIQ init handles RLC scheduler selection, direct/RLC-backdoor firmware start addresses, MES enablement, KIQ queue init, optional KIQ-pipe resource programming for unified MES, and scheduler init.

## Dependencies
Dependencies include AMDGPU core/MES helpers, GFX v12 helpers, SOC15/SOC21 register access, GC 12 generated register offsets/masks, GC 11 default MQD values, `v12_structs.h`, `mes_v12_api_def.h`, firmware loading, KIQ packet managers, BO/ring/writeback/fence helpers, and VM hub classification macros for TLB invalidation.

## Integration points
The file integrates with `adev->mes.funcs`, common MES init/fini and microcode loading, AMDGPU firmware load modes, KIQ scheduling, legacy queue mapping, `amdgpu_mes_map_legacy_queue`, isolation enforcement, unmapped doorbell hardware registers, aggregated doorbell registers by priority level, GFX/compute/SDMA queue reset MMIO paths, and VM invalidation through `invalidate_tlbs_pasid`.

## Risks
Unified MES changes which ring and pipe carry legacy, misc, reset, and resource packets; pipe selection must stay consistent with firmware expectations. `mes_v12_0_add_hw_queue` assigns `is_aql_queue` and `gds_size` twice, which is redundant and worth watching during edits. `mes_v12_0_set_hw_resources_1` return values are ignored in some call sites. Firmware response status uses the lower 32 bits of a 64-bit writeback value, so debugging failures depends on preserving upper 32-bit diagnostic data. Queue reset MMIO paths directly touch GC/SDMA registers and depend on correct mutex/safe-mode sequencing.

## Test/build signals
Build signals include successful compilation with GC 12 and MES v12 API headers plus firmware declarations for `gc_12_0_*_mes`, `mes1`, and `uni_mes`. Runtime signals include successful direct or RLC-backdoor firmware initialization, KIQ and scheduler ring init, `SET_HW_RSRC` and scheduler status packet completion on the correct pipes, aggregated doorbell programming, unmapped doorbell recovery behavior, queue add/remove/reset success, and PASID TLB invalidation completion through the KIQ pipe.
