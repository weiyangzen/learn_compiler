# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v9.c

## Purpose

This file is the main KFD-to-KGD implementation for GFX9 hardware. It provides reusable compute queue, HIQ, SDMA, PASID/VMID, interrupt, VM, occupancy, wave-control, debugger, wait-count, trap-handler, queue address, and queue reset helpers used directly by GFX9 devices and reused by later GFX9-derived files.

## Important APIs/Data Structures

- `kgd_gfx_v9_lock_srbm()`, `kgd_gfx_v9_unlock_srbm()`, `kgd_gfx_v9_acquire_queue()`, `kgd_gfx_v9_get_queue_mask()`, and `kgd_gfx_v9_release_queue()` control queue register selection.
- `kgd_gfx_v9_program_sh_mem_settings()`, `kgd_gfx_v9_set_pasid_vmid_mapping()`, and `kgd_gfx_v9_init_interrupts()` configure memory and interrupt state.
- `struct v9_mqd` and `struct v9_sdma_mqd` are consumed by MQD cast helpers.
- `kgd_gfx_v9_hqd_load()`, `kgd_gfx_v9_hiq_mqd_load()`, `kgd_gfx_v9_hqd_dump()`, `kgd_gfx_v9_hqd_is_occupied()`, `kgd_gfx_v9_hqd_destroy()`, and local SDMA helpers implement queue lifecycle.
- Debugger helpers include wave control, launch stall, debug trap enable/disable, trap override validation and programming, launch mode, address watches, IQ wait times, and trap handler settings.
- `kgd_gfx_v9_get_cu_occupancy()` reports CU wave occupancy by reading SPI/SQ state.
- `kgd_gfx_v9_hqd_get_pq_addr()`, `kgd_gfx_v9_hqd_reset()`, and `kgd_gfx_v9_hqd_sdma_get_doorbell()` support diagnostics and recovery.
- `gfx_v9_kfd2kgd` exports the full callback table.

## Control Flow

- Queue load selects a MEC/pipe/queue, writes MQD-derived HQD registers, optionally reads the user write pointer using the common no-fault macro, and activates the queue.
- HIQ load sets up the high-priority queue with doorbell and MQD state.
- SDMA queue lifecycle computes RLC offsets, writes or dumps SDMA queue registers, checks occupancy by queue base, and destroys with timeout polling.
- Debugger paths manipulate per-VMID trap state, wave launch mode/stall, trap override masks, watchpoints, and trap handler base addresses.
- CU occupancy locks SPI/CSQ mutexes, reads wave counts across queues, and returns aggregate occupancy information.

## Dependencies

- Includes AMDGPU/KFD bridge headers, GFX9 GC, SDMA, ATHUB, OSS, SOC15, `v9_structs.h`, `gfx_v9_0.h`, and KFD ioctl UAPI headers.
- Uses AMDGPU MMIO, SOC15 register offset helpers, and queue selection macros.
- Exposes prototypes through `amdgpu_amdkfd_gfx_v9.h` for reuse by Arcturus, Aldebaran, and GC 9.4.3 files.

## Integration Points

- `gfx_v9_kfd2kgd` is used by base GFX9 KFD devices.
- Many helpers are shared by Arcturus, Aldebaran, and GC 9.4.3 callback tables.
- Integrates with KFD scheduler MQDs, debugger APIs, VM fault/PASID attribution, trap-handler setup, and reset recovery.

## Risks

- This is a shared implementation; behavioral changes can affect several derived hardware families.
- SRBM locking and instance handling must be balanced or subsequent register accesses can hit the wrong queue.
- Debug trap, address watch, and trap mask operations are sensitive to per-VMID state and hardware bit encodings.
- CU occupancy reads require careful mutex handling and correct queue-to-CU interpretation.
- Queue destroy/reset paths can time out on wedged hardware and must not leave selected registers locked.

## Test/Build Signals

- Build signal: compilation validates GFX9 register names, MQD layouts, exported prototypes, and all callback assignments.
- Runtime signal: compute/HIQ/SDMA queue lifecycle, PASID mapping, interrupts, VM page table base, trap handler setup, and reset exercise core behavior.
- Debug signal: wave control, launch stall/mode, trap override, address watches, IQ wait-count packet construction, and CU occupancy validate specialized paths.
