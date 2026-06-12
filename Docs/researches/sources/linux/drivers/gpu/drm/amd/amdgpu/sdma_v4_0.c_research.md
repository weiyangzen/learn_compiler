# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v4_0.c

## Purpose

This file implements the SDMA v4.0 family IP block for SOC15-era AMDGPU devices, covering IP versions including Vega10/12, Raven/Raven2/Picasso/Renoir/Green Sardine, Vega20, Arcturus, and Aldebaran-era v4.4.0 handling. It provides firmware setup, per-ASIC golden register programming, graphics and optional page SDMA rings, VM and buffer packet emitters, interrupt dispatch, clock/power-gating, debug state dumps, and RAS integration.

The implementation scales from one SDMA engine on APUs to multiple engines on large discrete GPUs. It uses SOC15 register offsets and per-instance register helper macros to abstract SDMA0 through SDMA7.

## Important APIs and Data Structures

- `sdma_v4_0_ip_funcs`: exported lifecycle table for the SDMA v4.0 IP manager integration.
- `sdma_v4_0_ip_block`: exported `amdgpu_ip_block_version` with major 4, minor 0, revision 0.
- `sdma_v4_0_ring_funcs` and `sdma_v4_0_page_ring_funcs`: graphics and page queue ring callback tables with 64-bit pointers, IB/fence/sync/VM flush helpers, tests, register wait/write callbacks, and secure submission support.
- `sdma_v4_0_vm_pte_funcs`: VM PTE copy/write/PTEPDE packet callbacks.
- `sdma_v4_0_buffer_funcs` and `sdma_v4_4_buffer_funcs`: buffer copy/fill callbacks, with larger transfer limits for IP versions at or above 4.4.0.
- `sdma_reg_list_4_0`: register list used for SDMA IP dump capture and printing.
- `sdma_v4_0_ras_fields`, `sdma_v4_0_ras_hw_ops`, and `sdma_v4_0_ras`: RAS field and callback data for SDMA 4.2.x.
- Golden register arrays encode IP-version and ASIC-specific defaults for SDMA 4.0, 4.1, 4.2, 4.3, Arcturus, and Aldebaran.

## Control Flow

`sdma_v4_0_early_init()` loads SDMA firmware, decides whether firmware supports the page queue, installs ring/buffer/VM/IRQ/RAS function tables, and returns to the IP manager. `sdma_v4_0_sw_init()` registers trap, SRAM ECC, VM hole, invalid doorbell, poll timeout, and SRBM write interrupt IDs for each instance. It initializes graphics rings, optional page rings, doorbell indices, VM hub selection, RAS software state, and an IP dump buffer.

`sdma_v4_0_hw_init()` handles APU power-gating disable, programs golden registers for non-SR-IOV devices, and calls `sdma_v4_0_start()`. Start either follows SR-IOV-safe disable/enable sequencing or manually loads microcode when PSP loading is not used. It resumes graphics rings and optional page rings instance by instance, enables UTC L1, unhalts engines, resumes RLC/power-gating setup, and runs ring tests for all enabled rings.

Ring resume programs ring buffer size, read/write pointer registers, writeback addresses, ring base, doorbell registers and offsets, minor pointer update sequencing, write pointer polling for SR-IOV, and IB enable bits. Page ring resume mirrors the graphics path using PAGE registers. Ring emission helpers use SDMA packet formats for indirect buffers, fences, HDP flush, pipeline sync, VM TLB flush, register write, and register wait.

Interrupt flow maps SOC15 IH client IDs back to SDMA instances. Trap IRQs process fences for graphics or page queues depending on ring ID and IP version. ECC IRQs are routed through shared SDMA ECC processing. VM hole, doorbell invalid, poll timeout, and SRBM write interrupts log decoded fault context and PASID task information when available. Illegal instruction IRQs mark the graphics ring scheduler faulty.

Shutdown disables context switching and engines, releases ECC IRQs when RAS is supported, and restores APU power-gating. Suspend/resume has an S0ix path where SMU retains SDMA state and the driver only toggles ring enablement.

## Dependencies

The file depends on AMDGPU core services, firmware helpers, SOC15 register access, generated SDMA register headers for several instance blocks, Vega10 SDMA packet definitions, IRQ source IDs, PCI IDs, and RAS helpers. Key external services include `amdgpu_sdma_init_microcode()`, `amdgpu_ring_init()`, `amdgpu_ring_test_helper()`, `amdgpu_irq_add_id()`, `amdgpu_sdma_ras_sw_init()`, `amdgpu_gmc_emit_flush_gpu_tlb()`, `amdgpu_dpm_set_powergating_by_smu()`, and NBIO HDP flush offset callbacks.

## Integration Points

- Exports `sdma_v4_0_ip_funcs` and `sdma_v4_0_ip_block` for IP discovery/registration.
- Installs ring callbacks into `adev->sdma.instance[i].ring` and, when supported, `adev->sdma.instance[i].page`.
- Registers memory-manager copy/fill support through `adev->mman.buffer_funcs` and chooses the page ring or graphics ring as the buffer function ring.
- Hooks VM page table updates through `amdgpu_sdma_set_vm_pte_scheds()`.
- Registers RAS behavior on `adev->sdma.ras`; IP 4.4.0 delegates to `sdma_v4_4_ras` from `sdma_v4_4.c`.
- IP state dump functions integrate with AMDGPU debug and reset diagnostics through `dump_ip_state` and `print_ip_state`.

## Risks

- Multiple ASIC generations share one implementation, so IP-version branches must stay synchronized with firmware features, doorbell layout, RAS support, and golden settings.
- Page queue enablement is firmware-gated and explicitly disabled for some SR-IOV paths because reload behavior is unsafe.
- RLC compute queue support remains a TODO stub.
- Soft reset is a TODO, meaning reset recovery relies on higher-level or other reset mechanisms.
- Some paths use different ring IDs for page queues depending on IP version, making interrupt routing easy to regress.
- `sdma_v4_0_update_medium_grain_light_sleep()` loops over instances but reads/writes instance 0 inside the loop, which is likely intentional for some APUs or a latent multi-instance bug.
- RAS v4.0 counting treats only single-error-detected fields as correctable and sets uncorrectable count to zero; newer v4.4.0 RAS uses a different model.

## Test and Build Signals

Build signals include successful compilation with SOC15 and SDMA register headers and successful linkage of exported symbols. Runtime validation is centered on `amdgpu_ring_test_helper()`, `sdma_v4_0_ring_test_ring()`, and `sdma_v4_0_ring_test_ib()`, which write `0xDEADBEEF` through SDMA and verify memory/fence completion. Additional signals include firmware load failures, page queue ring test failures, idle wait timeouts, RAS counter reads/resets, and debug IP dump population.
