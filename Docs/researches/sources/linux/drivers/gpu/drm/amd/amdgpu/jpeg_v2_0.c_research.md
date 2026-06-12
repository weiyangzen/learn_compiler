# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v2_0.c

## Purpose
This file implements the amdgpu JPEG v2.0 IP block. It handles one JPEG decode ring, software allocation/resume, hardware start/stop, static power gating, clock gating, interrupt processing, per-queue reset, register dump setup, and reusable PACKETJ ring emitters that later JPEG generations import.

## Important APIs/Data Structures
- `jpeg_v2_0_ip_block` exports the AMD IP block descriptor for JPEG major 2 minor 0.
- `jpeg_v2_0_ip_funcs` provides lifecycle, idle, power-gating, clock-gating, and IP state dump callbacks.
- `jpeg_v2_0_dec_ring_vm_funcs` defines decode ring behavior and reuses common amdgpu JPEG tests and parser.
- Public ring emitters include `jpeg_v2_0_dec_ring_emit_ib()`, `emit_fence()`, `emit_vm_flush()`, `emit_wreg()`, `emit_reg_wait()`, `insert_start()`, `insert_end()`, and `nop()`.
- `jpeg_reg_list_2_0[]` lists key JPEG registers for IP state dump support.

## Control Flow
Early init declares one JPEG instance and ring, then installs ring and IRQ callbacks. Software init registers the JPEG decode interrupt, initializes common JPEG software state, resumes firmware state, configures a doorbell-backed ring, records internal/external pitch offsets, initializes register dump support, and publishes reset masks. Hardware init enables the VCN doorbell range and runs the ring test.

Power ungating calls DPM enable, disables PGFSM power gating, disables clock gating, programs tiling and JMI/system interrupt state, and initializes JRBC ring buffer registers. Gating resets JMI, enables JPEG CGC, enables PGFSM power gating, and disables DPM JPEG clocks. Ring reset wraps stop/start with `amdgpu_ring_reset_helper_begin/end`. IRQ processing handles `VCN_2_0__SRCID__JPEG_DECODE` by processing fences on the decode ring.

## Dependencies
The file depends on amdgpu core, `amdgpu_jpeg.h`, `amdgpu_pm.h`, SOC15 register helpers, `jpeg_v2_0.h`, VCN 2.0 offset/mask headers, and VCN 2.0 interrupt source IDs. It uses generic JPEG software helpers, ring helpers, GMC TLB flush emission, NBIO doorbell range programming, DPM JPEG enablement, and sysfs reset-mask helpers.

## Integration Points
`jpeg_v2_0_ip_block` is registered by ASIC discovery code for JPEG 2.0 hardware. Later files such as v2.5, v3.0, v4.0, v4.0.5, and v5.0.0 reuse several v2.0 ring emitters because their packet formats remain compatible. Reset support integrates with `amdgpu_get_soft_full_reset_mask()`, per-queue reset when not SR-IOV VF, and JPEG reset-mask sysfs.

## Risks
The ring emitters use hard-coded internal register offsets and packet sizes; later generations that reuse these helpers must have compatible offsets. `jpeg_v2_0_dec_ring_emit_fence()` warns on 64-bit fence flags and only emits 32-bit sequence values. Power-gating transitions depend on PGFSM wait results and can fail if hardware status bits do not converge.

## Test/Build Signals
Build should resolve v2.0 register names and exported ring emitter prototypes. Runtime signals include successful `amdgpu_ring_test_helper()`, working JPEG decode IB tests through the common helper, correct fence completion on decode interrupts, and successful register dump/sysfs reset-mask initialization.
