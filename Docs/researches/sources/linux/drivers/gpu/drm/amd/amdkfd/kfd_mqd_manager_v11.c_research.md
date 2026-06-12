# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v11.c

## Purpose
This file implements MQD manager operations for GFX11 devices. It adapts the GFX10-style compute/SDMA MQD flow to v11 structures, adds debugger workaround CU-mask modes, atomics acknowledgement programming, MES-aware SDMA allocation behavior, and v11 SDMA polling/scheduling fields.

## Important APIs/Data Structures
The exported initializer is `mqd_manager_init_v11`. Key functions include `update_cu_mask`, `init_mqd`, `update_mqd`, `get_wave_state`, `checkpoint_mqd`, `restore_mqd`, `init_mqd_hiq`, `destroy_hiq_mqd`, `init_mqd_sdma`, and `update_mqd_sdma`. Data structures are `struct v11_compute_mqd`, `struct v11_sdma_mqd`, and `struct kfd_context_save_area_header`.

## Control Flow
Allocation aligns MQD size with `AMDGPU_MQD_SIZE_ALIGN`. Compute init zeroes the aligned MQD, sets static CU masks to either full or debug workaround masks, initializes persistent/PQ/MQD base/quantum/debug fields, enables PCIe atomics acknowledgment when supported, configures AQL and CWSR, and updates queue fields. CU-mask update either applies debug workaround enable/disable masks or maps a user CU mask across up to eight SE fields. Update programs PQ base, rptr/wptr poll addresses, doorbell, IB/EOP controls, VMID, AQL no-update-rptr and queue-full behavior, CWSR control, priority, and active state. SDMA init zeroes either PAGE_SIZE under MES or the v11 SDMA struct otherwise; SDMA update enables F32 WPTR polling and programs scheduling quantum.

## Dependencies
The file depends on v11 structures, GC 11 masks/offsets, generic MQD helpers, uaccess, amdgpu atomics support checks, and global `amdgpu_sdma_phase_quantum`.

## Integration Points
GFX11 DQM uses this initializer for CP, HIQ, DIQ, and SDMA managers. MES integration affects SDMA allocation/free paths. Debugger, CWSR, CRIU checkpoint/restore, HIQ unmap, and SDMA hardware queue callbacks all enter through the manager table.

## Risks
MES mode changes SDMA MQD allocation from shared HIQ/SDMA memory to generic aligned MQD allocation, so mismatched free paths would corrupt memory. Debug workaround flags can override CU masks and must be coordinated with debugger state. Atomics acknowledgement bit programming depends on amdgpu capability detection. The SDMA manager assigns compute checkpoint/restore helpers in the initializer, which should be reviewed against expected SDMA checkpoint layout.

## Test/Build Signals
Build signals include v11 masks and MES shared-resource fields. Runtime validation should cover CP and SDMA queue creation with MES on and off, debugger CU workaround toggles, atomics-capable queues, wave-state header reporting, AQL queue operation, and HIQ unmap during teardown.
