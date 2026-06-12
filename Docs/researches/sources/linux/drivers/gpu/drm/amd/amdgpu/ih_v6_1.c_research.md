# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/ih_v6_1.c

## Purpose

This file implements the AMDGPU IH version 6.1 interrupt handler block. It is structurally similar to IH v6.0 but targets OSSSYS 6.1 registers and adjusts initialization details for newer hardware, including IRQ domain creation and different ring sizes.

## Important APIs/data structures

The exported descriptor is `ih_v6_1_ip_block`, backed by `ih_v6_1_ip_funcs`. `ih_v6_1_funcs` is installed as `adev->irq.ih_funcs` and supplies write-pointer retrieval, IV decoding, timestamp decoding, and read-pointer programming.

Important helpers include `ih_v6_1_init_register_offset`, `force_update_wptr_for_self_int`, `ih_v6_1_toggle_ring_interrupts`, `ih_v6_1_rb_cntl`, `ih_v6_1_enable_ring`, `ih_v6_1_irq_init`, `ih_v6_1_get_wptr`, `ih_v6_1_irq_rearm`, and `ih_v6_1_self_irq`. It uses the same AMDGPU IRQ data structures as v6.0: `amdgpu_ih_ring`, `amdgpu_ih_regs`, `amdgpu_irq_src`, and `amdgpu_iv_entry`.

## Control flow

Early init calls `amdgpu_irq_add_domain`, then installs IH and self-IRQ callbacks. Software init registers the IH self interrupt, allocates ring 0 with a 256 KiB size, allocates ring 1 on dGPUs, sets doorbell indices, initializes register offsets, allocates a PAGE_SIZE software IH ring, and initializes IRQ software state.

Hardware init disables interrupts, applies NBIO IH control, enables bus-address handling when firmware load mode requires it, programs the available rings, configures doorbell range, storm/flood controls, MSI storm delay, optional ring1 redirection, PCI bus mastering, and then reenables interrupts plus forced WPTR updates. The self IRQ writes the ring1 WPTR from IV source data and schedules `adev->irq.ih1_work`.

## Dependencies

Dependencies include `amdgpu.h`, `amdgpu_ih.h`, OSSSYS 6.1 register offset/mask headers, SOC15 register access helpers, PCI, PSP indirect register programming for SR-IOV, NBIO IH hooks, and common IV decode helpers.

## Integration points

The implementation integrates with the AMDGPU IP-block lifecycle through `ih_v6_1_ip_block`, the IRQ core through `amdgpu_irq_add_domain`, `amdgpu_irq_add_id`, `amdgpu_irq_init`, and self-IRQ processing, and low-level hardware through OSSSYS IH registers and doorbells. It is selected by ASIC code that includes `ih_v6_1.h`.

## Risks

Unlike v6.0, ring-enable code does not perform the explicit overflow-clear toggle sequence and `ih_v6_1_get_wptr` always clears the overflow bit rather than preserving SR-IOV overflow state in `ih->overflow`. These differences matter for regression analysis. Pointer updates still depend on correct doorbell programming and SR-IOV rearm behavior. The idle, wait-for-idle, and soft-reset hooks are placeholders.

## Test/build signals

Build validation should compile against OSSSYS 6.1 headers and resolve `ih_v6_1_ip_block`. Runtime validation should cover boot/resume, IRQ domain creation, ring0 and dGPU ring1 interrupt delivery, self-IRQ WPTR updates, storm/flood control programming, SR-IOV doorbell rearm, and absence of overflow warnings during interrupt stress.
