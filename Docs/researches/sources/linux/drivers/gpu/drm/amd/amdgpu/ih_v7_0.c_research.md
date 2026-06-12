# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/ih_v7_0.c

## Purpose

This file implements AMDGPU IH version 7.0 interrupt handling. It carries forward the ring setup, pointer management, self-IRQ handling, and clock/power gating patterns from v6.x while targeting OSSSYS 7.0 registers and adding special handling for OSSSYS 7.1 retry CAM and alternate register addresses.

## Important APIs/data structures

The exported descriptor is `ih_v7_0_ip_block`, with callbacks in `ih_v7_0_ip_funcs`. `ih_v7_0_funcs` supplies `get_wptr`, common IV decode helpers, timestamp decode helpers, and `set_rptr`.

Key helpers are `ih_v7_0_init_register_offset`, `force_update_wptr_for_self_int`, `ih_v7_0_toggle_ring_interrupts`, `ih_v7_0_enable_ring`, `ih_v7_0_setup_retry_doorbell`, `ih_v7_0_irq_init`, `ih_v7_0_get_wptr`, `ih_v7_0_irq_rearm`, and `ih_v7_0_update_ih_mem_power_gating`. The file also defines local v7.1 register constants for ring1 client config and `IH_CHICKEN`.

## Control flow

Early init installs IH and self-IRQ functions. Software init registers the self interrupt, allocates a 256 KiB primary ring, optionally allocates ring1 on dGPUs, initializes register offsets, and chooses the software ring size: `IH_SW_RING_SIZE` for OSSSYS 7.1.0 and PAGE_SIZE otherwise.

Hardware init disables interrupts, applies NBIO IH control, enables bus-address access for direct or RLC-backdoor firmware loading, sets up ring buffers and doorbells, configures storm and flood handling, redirects selected interrupts to ring1 for dGPUs, and handles OSSSYS 7.1 register address differences. On 7.1 it also allocates and programs the retry CAM doorbell, enables `IH_RETRY_INT_CAM_CNTL`, records the retry CAM doorbell index, and marks retry CAM enabled before reenabling interrupts.

## Dependencies

Dependencies include `amdgpu.h`, `amdgpu_ih.h`, OSSSYS 7.0 register headers, SOC15 helpers, PCI, NBIO IH hooks, PSP indirect register programming, common IV decoders, and `amdgpu_ip_version` checks for OSSSYS 7.1 handling.

## Integration points

The file integrates with AMDGPU IP-block registration through `ih_v7_0_ip_block`, with interrupt decoding through `adev->irq.ih_funcs`, with self-IRQ scheduling for ring1, and with hardware interrupt routing through OSSSYS registers, doorbells, and retry CAM state in `adev->irq`.

## Risks

The v7.1 conditional register addresses are local definitions rather than generated-header symbols, so they must stay synchronized with hardware definitions. Retry CAM setup adds extra doorbell allocation and state that must not collide with ring0/ring1 doorbells. As with v6.1, placeholder idle/wait/reset hooks do not provide real quiescence. Overflow recovery and doorbell rearm remain sensitive interrupt-loss points.

## Test/build signals

Build validation should compile against OSSSYS 7.0 headers and resolve local v7.1 constants. Runtime signals include successful initialization on both OSSSYS 7.0 and 7.1 devices, working ring0/ring1 interrupts, enabled retry CAM only on 7.1, stable suspend/resume, correct self-IRQ WPTR updates, and no interrupt floods or overflow warnings during GPU fault and interrupt stress.
