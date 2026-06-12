# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v3_0.c

## Purpose
This file implements the single-instance JPEG v3.0 IP block. It follows the v2.0 ring model while adding v3 register headers, harvesting behavior for most UVD 3.x variants, static power-gating setup, encode/decode tiling register programming, and per-queue reset support.

## Important APIs/Data Structures
- `jpeg_v3_0_ip_block` exports the JPEG major 3 minor 0 descriptor.
- `jpeg_v3_0_ip_funcs` provides lifecycle, idle, clock-gating, power-gating, and IP state dump callbacks.
- `jpeg_v3_0_dec_ring_vm_funcs` defines the decode ring table and reuses v2.0 command emitters.
- `jpeg_reg_list_3_0[]` defines the register set dumped by common JPEG IP state helpers.

## Control Flow
Early init conditionally checks `mmCC_UVD_HARVESTING`; UVD 3.1.1 and 3.1.2 skip this check, while other variants return `-ENOENT` if UVD is disabled. Software init registers the JPEG decode interrupt, initializes/resumes common JPEG state, configures one doorbell-backed ring, records pitch offsets, initializes register dump support, and publishes reset masks.

Start enables JPEG clocks through DPM if available, disables static power gating, disables clock gating, programs GFX10 address config for decode and encode, enables JMI and JRBC interrupts, and initializes JRBC ring buffer registers. Stop reverses the sequence by resetting JMI, enabling CGC, enabling static PG, and disabling JPEG DPM. Ring reset wraps stop/start in reset helper calls.

## Dependencies
The file depends on amdgpu core, `amdgpu_jpeg.h`, `amdgpu_pm.h`, SOC15 helpers, `jpeg_v2_0.h`, VCN 3.0 offset/mask headers, and VCN 2.0 interrupt IDs. It uses shared JPEG software, ring, register dump, DPM, and reset-mask helpers.

## Integration Points
ASIC discovery registers `jpeg_v3_0_ip_block` for v3.0 hardware. The ring function table reuses v2.0 PACKETJ emitters, so the v3.0 lifecycle code only provides register access, power, IRQ, and ring pointer methods. IRQ processing completes fences on `adev->jpeg.inst->ring_dec`.

## Risks
The harvest exception for UVD 3.1.1/3.1.2 is version-specific; expanding v3 hardware support requires revisiting that switch. The file reuses v2.0 emitters and internal offsets, so register layout compatibility is assumed. Static power-gating waits can fail and block startup or shutdown.

## Test/Build Signals
Signals include successful ring initialization and test, correct behavior when harvested hardware returns `-ENOENT`, successful JPEG decode IB tests, reset-mask sysfs creation, and fence completion on `VCN_2_0__SRCID__JPEG_DECODE`.
