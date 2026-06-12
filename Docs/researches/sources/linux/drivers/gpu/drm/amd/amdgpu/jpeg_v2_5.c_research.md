# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v2_5.c

## Purpose
This file implements JPEG v2.5/v2.6 support for ASICs with up to two JPEG hardware instances. It adds instance harvesting, per-instance rings and doorbells, v2.6-specific deep-sleep start/end packets, RAS poison interrupt support for v2.6, and shared lifecycle/power management for the two exported IP block versions.

## Important APIs/Data Structures
- `jpeg_v2_5_ip_block` and `jpeg_v2_6_ip_block` export separate IP descriptors using shared implementation callbacks.
- `jpeg_v2_5_ip_funcs` and `jpeg_v2_6_ip_funcs` provide lifecycle and power/clock gating callbacks.
- `jpeg_v2_5_dec_ring_vm_funcs` and `jpeg_v2_6_dec_ring_vm_funcs` differ mainly in start/end packet helpers.
- `amdgpu_ih_clientid_jpeg[]` maps instance index to `SOC15_IH_CLIENTID_VCN` or `SOC15_IH_CLIENTID_VCN1`.
- `jpeg_v2_6_ras` and `jpeg_v2_6_ras_hw_ops` provide poison status querying for v2.6.

## Control Flow
Early init sets one ring per JPEG instance and probes `mmCC_UVD_HARVESTING` for each of two possible instances. If both are harvested, init returns `-ENOENT`. Software init registers decode and poison IRQs for each live instance, initializes common JPEG state, configures rings with instance-specific doorbell offsets and MMHUB selection, registers RAS support, installs register dump support, and publishes reset masks.

Hardware init programs each live instance's doorbell range and tests its ring. Start/stop loops across unharvested instances, programming JRBC ring registers and clock gating per instance. v2.6 start/end ring packets target `PCTL0_MMHUB_DEEPSLEEP_IB` and encode the ring instance in the bit position. Interrupt processing maps VCN client ID to JPEG instance and processes the matching decode ring fence.

## Dependencies
The file includes amdgpu core, `amdgpu_jpeg.h`, SOC15 helpers, `jpeg_v2_0.h` for shared ring emitters, `jpeg_v2_5.h`, VCN 2.5 offsets/masks, and VCN 2.0 interrupt IDs. It depends on common JPEG software, RAS, ring, doorbell, and reset-mask helpers.

## Integration Points
ASIC discovery selects either `jpeg_v2_5_ip_block` or `jpeg_v2_6_ip_block`. The implementation integrates with `amdgpu_jpeg_ras_sw_init()` only when v2.6 RAS functions are installed. It reuses the v2.0 IB, fence, VM flush, register wait/write, and nop emitters for command submission.

## Risks
Instance harvesting and ring setup must stay consistent; touching harvested instances would access disabled hardware. v2.5 selects MMHUB1 for IP version 2.5.0 but MMHUB0 otherwise, so incorrect IP-version detection can flush the wrong VM hub. The RAS poison query loops over all configured instances, so harvest handling in RAS paths must remain consistent with early init.

## Test/Build Signals
Signals include successful init with one or two live instances, skipped init when both are harvested, successful per-instance ring tests, fence completion routed by VCN client ID, and RAS poison interrupt/query paths working on v2.6 hardware.
