# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/uvd/uvd_4_0_d.h

## Purpose

This UVD 4.0 register address header defines direct and indexed register constants for AMD's Unified Video Decoder block. It gives AMDGPU UVD code symbolic names for firmware communication, memory-interface setup, clock and power controls, ring-buffer operation, status/timeout handling, and decode address configuration.

## Important APIs/Data Structures

The file contains only preprocessor macros under `UVD_4_0_D_H`.

- Indexed `ixUVD_*` constants cover LMI cache/swap/address-extension controls, CGC memory/control registers, and MIF address configuration.
- Direct `mmUVD_*` constants cover semaphores, GP/VCPU command/data registers, engine control, UDEC address config, context index/data, CGC gate/status/control, LMI controls, master interrupt, MPC controls, ring-buffer controller state, status, timeout controls, and soft reset.
- `mmUVD_GP_SCRATCH4` shares offset `0x3D38`, while this same offset is also named `mmUVD_VCPU_CACHE_OFFSET1` in the cache region.
- VCPU cache registers in this header use offsets `0x3D36..0x3D3B`, unlike the `0x3D82..0x3D87` placement seen in 3.1/4.2/5.0 headers in this subset.

## Control Flow

There is no control flow in the header. It supports external UVD setup flows: configure memory and tiling, program firmware/VCPU cache regions, start the engine, set up ring and indirect-buffer addresses, use GP/VCPU mailboxes to communicate with firmware, and monitor status or timeout registers.

## Dependencies

The header has no includes or type definitions. It depends on `uvd_4_0_sh_mask.h` for field definitions and on AMDGPU register helpers for direct `mm` and indexed `ix` register access. Firmware command semantics are outside this file.

## Integration Points

Integration points include UVD 4.0 firmware loading, decode job scheduling, ring-buffer command submission, LMI/MIF memory setup, clock-gating management, power-gating state checks, and reset/recovery. The scratch/cache offset overlap is an important integration detail for code that names the same address differently depending on context.

## Risks

Generation-specific offsets must not be assumed from UVD 3.1 or 4.2. The cache register placement and `GP_SCRATCH4` alias can confuse shared helper code. Indexed registers require indirect access rather than the direct MMIO path. A wrong register selection can prevent firmware boot, break decode submission, or corrupt memory-interface configuration.

## Test/Build Signals

Build signals are successful references from UVD 4.0-specific driver paths. Runtime signals include firmware boot, VCPU cache setup, ring-buffer pointer progress, decode completion, clock/power-gating transitions, semaphore handling, and successful reset after a simulated or real UVD fault.
