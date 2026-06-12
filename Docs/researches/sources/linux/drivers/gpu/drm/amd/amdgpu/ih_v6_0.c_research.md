# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/ih_v6_0.c

## Purpose

This file implements the AMDGPU interrupt handler IP block for IH version 6.0. It initializes hardware interrupt rings, configures write/read pointer handling, enables interrupt delivery, handles the self-interrupt used to update ring 1 write pointers, and exposes the implementation through AMDGPU IP-block and IH function tables.

## Important APIs/data structures

The central exported object is `ih_v6_0_ip_block`, a `struct amdgpu_ip_block_version` with type `AMD_IP_BLOCK_TYPE_IH` and callbacks in `ih_v6_0_ip_funcs`. The file also installs `ih_v6_0_funcs` into `adev->irq.ih_funcs`, providing `.get_wptr`, `.decode_iv`, `.decode_iv_ts`, and `.set_rptr`.

Important internal helpers include `ih_v6_0_init_register_offset`, `force_update_wptr_for_self_int`, `ih_v6_0_toggle_ring_interrupts`, `ih_v6_0_enable_ring`, `ih_v6_0_irq_init`, `ih_v6_0_get_wptr`, `ih_v6_0_irq_rearm`, and `ih_v6_0_set_rptr`. It operates on `struct amdgpu_device`, `struct amdgpu_ih_ring`, `struct amdgpu_ih_regs`, `struct amdgpu_irq_src`, and `struct amdgpu_iv_entry`.

## Control flow

Early init installs IH and self-IRQ callbacks. Software init registers the IH self interrupt source, allocates ring 0, optionally ring 1 for non-APU dGPUs, initializes register offsets, allocates the software IH ring, and calls `amdgpu_irq_init`. Hardware init disables existing interrupts, lets NBIO configure IH control, programs bus-address behavior when direct or RLC-backdoor firmware loading is used, enables each allocated ring, configures doorbells, storm/flood controls, optional ring1 redirection, sets PCI bus mastering, reenables interrupts, and enables forced WPTR updates for self interrupts.

At interrupt processing time, `ih_v6_0_get_wptr` reads writeback memory, falls back to the hardware WPTR on overflow, clears overflow state, advances `ih->rptr` if needed, and returns a masked write pointer. `ih_v6_0_set_rptr` writes the read pointer through a doorbell or register and rearms SR-IOV doorbells when necessary.

## Dependencies

The implementation depends on `amdgpu.h`, `amdgpu_ih.h`, SOC15 register helpers, OSSSYS 6.0 register offset/mask headers, PCI support, PSP indirect register programming for SR-IOV, NBIO IH hooks, and common interrupt decode helpers. It also depends on firmware load mode and APU/dGPU flags to choose address-space and ring allocation behavior.

## Integration points

The file integrates with the AMDGPU device lifecycle through `amd_ip_funcs`, with the IRQ subsystem through `amdgpu_irq_add_id`, `amdgpu_irq_init`, `amdgpu_irq_fini_sw`, and the self-IRQ source, and with hardware through OSSSYS IH registers. Ring 1 is redirected for selected dGPU interrupt sources, while the software ring is enabled separately for synthetic/software interrupt delivery.

## Risks

Ring pointer programming is sensitive to doorbell loss, SR-IOV indirect register access, and overflow clearing order. v6.0 explicitly toggles `WPTR_OVERFLOW_CLEAR` during ring enable and tracks SR-IOV overflow via `ih->overflow`; changing this sequence could lose interrupt vectors. The idle/wait/reset callbacks are placeholders, so lifecycle callers cannot rely on real hardware quiescence checks.

## Test/build signals

Build signals are successful compilation with OSSSYS 6.0 register headers and linkage of `ih_v6_0_ip_block`. Runtime signals include successful driver load/resume, working MSI interrupt delivery, no IH overflow warnings under load, self-interrupt updates for ring 1, correct suspend/resume reinitialization, and stable operation in both bare-metal and SR-IOV modes.
