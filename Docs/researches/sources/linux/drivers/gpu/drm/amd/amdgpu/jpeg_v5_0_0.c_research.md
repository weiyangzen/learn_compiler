# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v5_0_0.c

## Purpose
This file implements JPEG v5.0.0 support for a single JPEG decode ring. It updates the lifecycle to VCN 5.0 interrupt/register names, supports optional JPEG dynamic power gating through SOC24 DPG SRAM programming, and reuses v4.0.3 ring command emitters for IB, fence, VM flush, start/end, and register operations.

## Important APIs/Data Structures
- `jpeg_v5_0_0_ip_block` exports the JPEG 5.0.0 IP descriptor.
- `jpeg_v5_0_0_ip_funcs` provides lifecycle, idle, clock-gating, power-gating, and IP state dump callbacks.
- `jpeg_v5_0_0_dec_ring_vm_funcs` binds v5 ring pointer methods to v4.0.3 command emitters.
- `jpeg_reg_list_5_0[]` defines registers captured by JPEG IP state dumps.
- DPG helpers include `jpeg_engine_5_0_0_dpg_clock_gating_mode()`, `jpeg_v5_0_0_start_dpg_mode()`, and `jpeg_v5_0_0_stop_dpg_mode()`.

## Control Flow
Early init declares one JPEG instance and ring, then installs ring and IRQ callbacks. Software init registers the VCN 5.0 JPEG decode interrupt, initializes common JPEG state, configures a doorbell-backed ring on MMHUB0, records pitch offsets, initializes register dump support, and publishes reset masks.

Hardware init programs the VCN doorbell range and skips the ring test if JPEG DPG is enabled because pause DPG is not implemented; otherwise it runs the ring test. Normal start enables DPM JPEG clocks, then either enters DPG mode or disables power gating and clock gating, programs decode tiling, enables JMI/JRBC interrupts, programs VCN JPEG DB control, and initializes JRBC ring registers. DPG mode writes clock-gating, tiling, interrupt, and NOP entries either directly or into PSP-managed SRAM, then initializes the ring buffer. Stop exits DPG mode or resets JMI, enables CG/PG, and disables DPM JPEG clocks.

## Dependencies
The file includes amdgpu core, JPEG/PM helpers, SOC15 helpers, `jpeg_v2_0.h`, `jpeg_v4_0_3.h`, VCN 5.0 offset/mask headers, VCN 5.0 interrupt IDs, and `jpeg_v5_0_0.h`. It depends on SOC24 JPEG DPG macros, PSP SRAM update helpers, NBIO doorbell programming, and common JPEG ring/reset helpers.

## Integration Points
`jpeg_v5_0_0_ip_block` is selected by ASIC discovery for JPEG 5.0.0 hardware. The command submission path is integrated with v4.0.3 exported helpers, while lifecycle and ring pointer methods remain v5-specific. Interrupt handling routes `VCN_5_0__SRCID__JPEG_DECODE` to `amdgpu_fence_process()` on the single decode ring.

## Risks
Ring tests are skipped under JPEG DPG, so failures in DPG SRAM programming may only appear during real decode work. v5.0.0 relies on v4.0.3 command emitters and internal offsets; this is safe only while the packet layout remains compatible. `jpeg_v5_0_0_start_dpg_mode()` calls `jpeg_v5_0_0_enable_power_gating()` before setting PG mode, so power-state sequencing should be verified carefully on hardware.

## Test/Build Signals
Signals include successful VCN 5.0 interrupt registration, ring initialization and test when DPG is disabled, expected skip of ring test under DPG, successful PSP SRAM updates for indirect DPG, fence completion on VCN 5 JPEG decode interrupts, and reset helper stop/start recovery after ring timeouts.
