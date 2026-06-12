# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v4_0_5.c

## Purpose
This file implements JPEG v4.0.5/v4.0.6 lifecycle support. It supports one or two JPEG instances depending on UVD IP version, static power gating through IPX DLDO registers, optional dynamic power gating with PSP SRAM updates, per-instance doorbells, interrupt routing through VCN/VCN1 client IDs, and common JPEG ring/reset integration.

## Important APIs/Data Structures
- `jpeg_v4_0_5_ip_block` exports the JPEG 4.0.5 IP descriptor.
- `jpeg_v4_0_5_ip_funcs` provides lifecycle, idle, power-gating, clock-gating, and state dump callbacks.
- `jpeg_v4_0_5_dec_ring_vm_funcs` binds v4.0.5 ring pointer methods to v2.0 command emitters.
- `amdgpu_ih_clientid_jpeg[]` maps instance index to VCN interrupt clients.
- DPG helpers include `jpeg_engine_4_0_5_dpg_clock_gating_mode()`, `jpeg_v4_0_5_start_dpg_mode()`, and `jpeg_v4_0_5_stop_dpg_mode()`.

## Control Flow
Early init selects one JPEG instance for UVD 4.0.5 and two for UVD 4.0.6; other versions fail with `-EINVAL`. Software init registers decode and poison source IDs for each unharvested instance, initializes common JPEG state, configures one doorbell-backed ring per live instance, initializes register dump support, and publishes reset masks.

Hardware init skips ring testing when JPEG DPG is enabled, otherwise tests each live ring. Start enables DPM JPEG clocks, programs each ring's doorbell range and VCN JPEG DB control, then either starts DPG mode or follows static PG startup: disable static PG, disable CG, program tiling, enable JMI/JRBC interrupt, and initialize JRBC ring registers. Stop either exits DPG mode or resets JMI, gates clocks, enables static PG, and finally disables DPM JPEG clocks. Interrupt processing maps VCN client ID to instance and handles decode fences or poison IRQs.

## Dependencies
The file includes amdgpu core, JPEG/PM helpers, SOC15 helpers, `jpeg_v2_0.h`, `jpeg_v4_0_5.h`, `mmsch_v4_0.h`, VCN 4.0.5 offset/mask headers, and VCN 4.0 interrupt IDs. It relies on PSP SRAM update helpers for indirect DPG, NBIO doorbell programming, and common JPEG reset/ring helpers.

## Integration Points
ASIC discovery selects `jpeg_v4_0_5_ip_block`. The ring table reuses v2.0 packet emission helpers, so v4.0.5 contributes generation-specific register pointer and power code. DPG mode integrates with `adev->jpeg.indirect_sram` and `amdgpu_jpeg_psp_update_sram()`. Interrupt handling integrates poison events through `amdgpu_jpeg_process_poison_irq()`, but this file uses the instance IRQ source for poison registration rather than a separate RAS IRQ source.

## Risks
Ring tests are skipped under JPEG DPG because pause-DPG support is missing, reducing early failure detection. `jpeg_v4_0_5_wait_for_idle()` returns after the first live instance, so multi-instance idle waiting may not cover later instances. Poison IRQs are registered on `adev->jpeg.inst[i].irq`, so decode and poison source types share the same IRQ source and must remain compatible with processing logic.

## Test/Build Signals
Signals include successful init on UVD 4.0.5 and 4.0.6, expected `-EINVAL` on unsupported versions, working per-instance ring tests when DPG is off, successful PSP SRAM updates when indirect DPG is on, fence completion by VCN client ID, and decode/poison IRQ handling.
