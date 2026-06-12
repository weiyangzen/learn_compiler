# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mes_v11_0.c

## Purpose
This file implements the MES v11.0 AMDGPU IP block. It loads MES scheduler and KIQ firmware, initializes MES rings and MQDs, submits MES API packets, maps/removes/reset queues, handles legacy queue mapping, configures scheduler hardware resources, and coordinates KIQ handoff.

## Important APIs/data structures
The exported IP descriptor is `mes_v11_0_ip_block`. The MES callback table is `mes_v11_0_funcs`, implementing `add_hw_queue`, `remove_hw_queue`, legacy map/unmap, gang suspend/resume, misc operations, queue reset, and hung queue detect/reset. Ring behavior is defined by `mes_v11_0_ring_funcs`. Firmware and hardware programming use `MESAPI_*` packet unions, `v11_compute_mqd`, `amdgpu_ring`, `amdgpu_mes`, and MES pipe identifiers `AMDGPU_MES_SCHED_PIPE` and `AMDGPU_MES_KIQ_PIPE`.

## Control flow
`early_init` records hung-queue DB array layout and initializes microcode for enabled pipes. `sw_init` installs MES callbacks, initializes common MES state, allocates EOP buffers and MQD BOs, initializes KIQ and scheduler rings, and creates a `resource_1` BO used by newer MES firmware. Hardware init optionally direct-loads scheduler firmware, enables MES, initializes the scheduler queue through KIQ, sends `SET_HW_RSRC`, optionally sends `SET_HW_RSRC_1`, queries scheduler status, updates isolation policy, and marks MES ready while disabling driver use of KIQ. KIQ hardware init direct-loads scheduler/KIQ firmware when needed, enables MES, reads firmware versions, initializes KIQ, and optionally initializes the scheduler when legacy queue mapping is supported.

## Dependencies
Dependencies include firmware loading, AMDGPU core/MES helpers, SOC15/SOC21 register access, GFX v11 reset helpers, generated GC 11 register offsets/masks/defaults, `v11_structs.h`, and `mes_v11_api_def.h`. It also relies on KIQ packet manager functions and common BO/ring/fence/writeback helpers.

## Integration points
The file is the MES v11 implementation behind `adev->mes.funcs`. It integrates with `amdgpu_mes_init`, `amdgpu_mes_init_microcode`, KIQ queue mapping, RLC scheduler selection, GFX/compute/SDMA queue reset registers, firmware BO allocation, MES event logging buffers, isolation enforcement, and userqueue/KFD queue management through the MES add/remove/reset APIs.

## Risks
MES packet submission uses polling timeouts and writeback fences; firmware non-response can stall queue management until timeout and optionally spin under `halt_if_hws_hang`. Queue reset MMIO paths directly manipulate GFX/compute/SDMA registers under safe mode and mutexes, so incorrect queue identifiers can affect unrelated queues. Firmware version gates change behavior for legacy queue mapping, remove-after-reset, and `SET_HW_RSRC_1`. `mes_v11_0_hw_fini` is a no-op, so teardown responsibilities are concentrated in KIQ fini and SW fini.

## Test/build signals
Build signals include successful compilation against GC 11 register headers, MES v11 API definitions, and firmware declarations. Runtime signals include successful MES firmware loading, ring init, `SET_HW_RSRC` completion, scheduler status query success, KIQ ring tests, queue add/remove/reset packet completion, and correct hung queue DB array output for detect/reset workflows.
