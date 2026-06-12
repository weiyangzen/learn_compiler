# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v9.h

## Purpose

This header declares the reusable GFX9 KFD-to-KGD helper API. It exposes queue, VM, PASID, interrupt, debugger, occupancy, wait-count, trap-handler, queue reset, and SDMA doorbell helpers implemented in `amdgpu_amdkfd_gfx_v9.c` for use by base GFX9 and related generation-specific files.

## Important APIs/Data Structures

- Queue setup APIs include `kgd_gfx_v9_hqd_load()`, `kgd_gfx_v9_hiq_mqd_load()`, `kgd_gfx_v9_hqd_dump()`, `kgd_gfx_v9_hqd_is_occupied()`, `kgd_gfx_v9_hqd_destroy()`, `kgd_gfx_v9_acquire_queue()`, `kgd_gfx_v9_get_queue_mask()`, and `kgd_gfx_v9_release_queue()`.
- VM/PASID APIs include `kgd_gfx_v9_program_sh_mem_settings()`, `kgd_gfx_v9_set_pasid_vmid_mapping()`, `kgd_gfx_v9_get_atc_vmid_pasid_mapping_info()`, and `kgd_gfx_v9_set_vm_context_page_table_base()`.
- Debugger APIs include wave control, wave launch stall, trap enable/disable, trap override validation and programming, launch mode, address watch set/clear, IQ wait times, dequeue wait-count packet info, and trap-handler settings.
- Diagnostic/recovery APIs include `kgd_gfx_v9_get_cu_occupancy()`, `kgd_gfx_v9_hqd_get_pq_addr()`, `kgd_gfx_v9_hqd_reset()`, and `kgd_gfx_v9_hqd_sdma_get_doorbell()`.
- No new structures are defined; the interface uses `struct amdgpu_device`, `struct kfd_cu_occupancy`, opaque MQD pointers, scalar ids, and KFD preemption/debug types.

## Control Flow

- This header has no executable flow.
- It defines the callable surface that derived callback tables use to compose their `struct kfd2kgd_calls` entries from shared GFX9 functionality plus local overrides.

## Dependencies

- Depends on AMDGPU device declarations, KFD occupancy and preemption types, fixed-width integer types, user pointer annotations, and `struct mm_struct`.
- Semantically depends on `amdgpu_amdkfd_gfx_v9.c` and the GFX9 MQD/register layout expected by the implementation.

## Integration Points

- Included by Arcturus, Aldebaran, GC 9.4.3, and base GFX9 code to share common queue/debug/VM behavior.
- Provides the internal ABI for generation files that want GFX9 behavior without copying the implementation.
- The declared functions are assigned directly into `kfd2kgd_calls` tables.

## Risks

- Because this API is widely reused, prototype or semantic changes have broad blast radius across several hardware tables.
- Opaque MQD pointers leave layout compatibility to caller discipline.
- Some helpers take explicit `inst`, `pipe_id`, and `queue_id` values; wrong interpretation by a caller can program the wrong hardware queue.
- Debugger mask and trap APIs must stay aligned with KFD UAPI expectations.

## Test/Build Signals

- Build signal: all files including this header catch signature mismatches against the implementation and callback tables.
- Runtime signal: derived hardware using GFX9 helpers should pass compute queue, SDMA, VM, reset, and debugger tests.
- Integration signal: adding or removing callback-table fields should trigger review of this header and all generation reuse sites.
