# Research: sources/linux/drivers/gpu/drm/amd/include/vi_structs.h

## Purpose

This header defines Volcanic Islands queue, MQD, indirect-buffer state, and graphics metadata layouts used by AMDGPU. The structures model hardware-defined memory records, so their field order and size are part of the interface with command processor, SDMA, and preemption/context-save logic.

## Important APIs/data structures

- `struct vi_sdma_mqd` describes an SDMA memory queue descriptor with ring buffer addresses and pointers, write-pointer polling, IB base and size fields, doorbell fields, context status, and many reserved DWORDs. The final two reserved slots are repurposed as `sdma_engine_id` and `sdma_queue_id` for driver-internal use.
- `struct vi_mqd` is a large compute MQD layout containing compute dispatch registers, program/TBA/TMA pointers, VMID, resource limits, user data, timestamps, HQD queue state, EOP and context-save fields, packet templates, resource-setting packets, queue doorbell IDs, and reserved tail storage.
- `struct vi_mqd_allocation` wraps `struct vi_mqd` with driver-side poll/report/mask memory fields.
- `struct vi_ce_ib_state` and `struct vi_de_ib_state` record CE and DE indirect-buffer state for non-chained IB preemption metadata.
- `struct vi_ce_ib_state_chained_ib` and `struct vi_de_ib_state_chained_ib` extend those layouts for chained IB state.
- `struct vi_gfx_meta_data` and `struct vi_gfx_meta_data_chained_ib` combine CE/DE payloads, PFP IB base address, and padding to a 4KB metadata page.

## Control flow

There is no function control flow. The file defines binary layouts that other code allocates, fills, saves, restores, or maps to GPU-visible memory. Control is implicit in the field ordering: hardware and firmware consume fixed DWORD offsets rather than named C members.

## Dependencies

- Uses `uint32_t`, so includers must ensure fixed-width integer types are available before this header is compiled.
- Depends on hardware contracts for VI SDMA MQDs, compute MQDs, HQD state, and graphics preemption metadata.
- Does not include other files and does not define helper functions.

## Integration points

- Integrates with AMDGPU queue setup and scheduling code that programs SDMA and compute queues.
- Integrates with graphics preemption/context-save paths through CE/DE IB state and 4KB metadata structures.
- Doorbell, poll memory, report memory, dynamic CU mask, and dynamic RB mask fields are bridge points between CPU-managed allocation state and GPU queue execution state.
- Comments documenting DWORD counts and alignment requirements are part of the integration contract for firmware and hardware consumers.

## Risks

- Any field reordering, type-width change, or padding change can corrupt hardware-facing descriptors.
- The typo-like field names such as `cp_mqd_connect_endvi_sdma_mqd_pq_wptr`, `ce_constegnine_count`, and `de_constEngine_count` should not be "cleaned up" casually because external code may use the exact names.
- The structures rely on natural `uint32_t` packing; compiler or ABI assumptions that insert unexpected padding would break offsets.
- Reserved fields are not always unused; `vi_sdma_mqd` explicitly repurposes two reserved slots for driver-internal IDs.

## Test/build signals

- Build signals are successful compilation of all users that access these exact member names.
- Static layout checks, where available in consumers, should assert `sizeof` and `offsetof` values against the hardware specification.
- Runtime signals include successful SDMA queue creation, compute queue dispatch, doorbell updates, queue preemption, and graphics metadata save/restore on VI-family devices.
