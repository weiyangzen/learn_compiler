# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v2_4.c

## Purpose
`sdma_v2_4.c` implements the AMDGPU SDMA 2.4 IP block for Topaz/Iceland-era hardware. It loads SDMA firmware, initializes hardware rings, emits SDMA packets for IBs, fences, VM updates, buffer copy/fill, handles interrupts, and exposes the IP block lifecycle to AMDGPU.

## Important APIs/Data Structures
The exported object is `const struct amdgpu_ip_block_version sdma_v2_4_ip_block`. Major function tables are `sdma_v2_4_ip_funcs`, `sdma_v2_4_ring_funcs`, `sdma_v2_4_vm_pte_funcs`, `sdma_v2_4_trap_irq_funcs`, `sdma_v2_4_illegal_inst_irq_funcs`, and `sdma_v2_4_buffer_funcs`. Important state lives in `adev->sdma.instance[i]`, each `struct amdgpu_ring`, firmware headers, writeback slots, `adev->mman.buffer_funcs`, and IRQ sources.

## Control Flow
Early init sets `adev->sdma.num_instances`, loads per-instance firmware, installs ring/buffer/VM-PTE/IRQ callbacks, and registers firmware for SMU loading when needed. Software init registers trap and illegal instruction IRQ IDs, initializes two SDMA rings, and names them `sdma0` and `sdma1`. Hardware init programs golden registers, halts engines, configures ring buffers, writeback addresses, tiling, IB control, enables engines, then ring-tests each instance. Ring emitters write SDMA packet words for NOPs, indirect buffers, HDP flushes, fences/traps, pipeline sync, VM flushes, SRBM writes, PTE copies/writes, and copy/fill buffers. IRQ processing decodes instance and queue from `entry->ring_id`, processes fences on graphics queues, and faults schedulers on illegal instruction interrupts.

## Dependencies
The file depends on Linux delay/firmware/module support, AMDGPU core, ucode, tracing, VI helpers, VID definitions, OSS/GMC/GFX/BIF register headers, `iceland_sdma_pkt_open.h`, and VI Islands interrupt source IDs. It uses `amdgpu_ucode_request`, `amdgpu_ring_init`, `amdgpu_ring_test_helper`, `amdgpu_ib_schedule`, `amdgpu_irq_add_id`, `amdgpu_fence_process`, `drm_sched_fault`, `vi_srbm_select`, and SDMA packet macros.

## Integration Points
The IP block is registered as `AMD_IP_BLOCK_TYPE_SDMA` version 2.4. It provides copy/fill acceleration to the memory manager via `adev->mman.buffer_funcs`, VM PTE update scheduling via `amdgpu_sdma_set_vm_pte_scheds`, fence signaling through trap IRQs, firmware loading through AMDGPU ucode infrastructure, and suspend/resume/reset hooks through `amd_ip_funcs`.

## Risks
Firmware loading supports only `CHIP_TOPAZ` and calls `BUG()` otherwise. Compute/RLC queues are marked `XXX todo`, so only graphics SDMA rings are functionally initialized. `sdma_v2_4_soft_reset` reuses `tmp` after reading SDMA0 control, so the later SDMA1 busy test no longer obviously uses the original `SRBM_STATUS2` value; that deserves scrutiny. Ring and IB packet alignment is strict, with 8-DW padding and burst NOP behavior depending on firmware feature version. Interrupt queue handling ignores compute queues.

## Test/Build Signals
Build signals include firmware declarations for `topaz_sdma.bin` and `topaz_sdma1.bin`, register header compatibility, and successful construction of function tables. Runtime signals include firmware request success, `amdgpu_ring_test_helper` passing for both SDMA rings, `sdma_v2_4_ring_test_ring` and `sdma_v2_4_ring_test_ib` writing `0xDEADBEEF`, fence processing on trap IRQs, illegal instruction scheduler faults, and idle/wait-for-idle status from `mmSRBM_STATUS2`.
