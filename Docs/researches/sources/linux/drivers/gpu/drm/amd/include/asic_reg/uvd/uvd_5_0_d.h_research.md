# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/uvd/uvd_5_0_d.h

## Purpose

This UVD 5.0 address header maps the Unified Video Decoder register block for AMDGPU. It retains the common UVD control, memory, clock, ring, status, and timeout surfaces while adding 5.0-specific 64-bit BAR, VMID, SUVD clock-gating, expanded power tile, MIF, and JPEG-related registers.

## Important APIs/Data Structures

The file defines direct `mmUVD_*` and indexed `ixUVD_*` preprocessor constants under `UVD_5_0_D_H`.

- Common UVD surfaces include semaphores, GP/VCPU commands, engine control, UDEC address config, context index/data, CGC controls, LMI controls, MPC controls, VCPU cache regions, soft reset, RBC ring/IB controls, status, and timeout controls.
- 64-bit memory base registers include `mmUVD_LMI_RBC_RB_64BIT_BAR_*`, `mmUVD_LMI_RBC_IB_64BIT_BAR_*`, and `mmUVD_LMI_VCPU_CACHE_64BIT_BAR_*`.
- VMID-related ring registers include `mmUVD_LMI_RBC_IB_VMID`, `mmUVD_LMI_RBC_RB_VMID`, and indexed `ixUVD_LMI_VMID_INTERNAL*`.
- SUVD clock-gating registers appear as `mmUVD_SUVD_CGC_GATE`, `mmUVD_SUVD_CGC_STATUS`, and `mmUVD_SUVD_CGC_CTRL`.
- Power-gating registers move to `0x38c0..` and add `mmUVD_PGFSM_READ_TILE3..7`.
- 5.0 adds direct MIF address-config registers and `mmUVD_JPEG_ADDR_CONFIG`.

## Control Flow

This file has no executable control flow. It supports external UVD 5.0 setup flows: program 64-bit buffer bases and VMIDs, configure memory/address layouts, start firmware/VCPU, set up rings and indirect buffers, manage CGC/SUVD/power state, submit decode work, and monitor status or timeout state.

## Dependencies

The header has no direct includes. Correct use depends on a matching UVD 5.0 field header if present in the build, UVD firmware protocols, AMDGPU direct/indexed register helpers, and VMID/memory-management code that supplies the correct address and address-space values.

## Integration Points

The added 64-bit BAR and VMID registers integrate UVD 5.0 more directly with GPU virtual memory and high-address buffer placement. SUVD CGC and expanded PGFSM tile registers integrate with power management. `mmUVD_JPEG_ADDR_CONFIG` provides an integration point for JPEG-side address configuration in the same hardware family.

## Risks

The 5.0 map changes several addresses from older generations, including PGFSM and MIF areas, so shared code must select the correct generation. 64-bit base registers require high/low halves to be programmed consistently. VMID registers must match the memory context used for ring, IB, and cache buffers. Incorrect SUVD or power-gating programming can leave subblocks inaccessible.

## Test/Build Signals

Compile signals are successful references from UVD 5.0 paths. Runtime validation should include firmware boot with 64-bit buffer addresses, VMID-correct ring and IB submission, decode completion, SUVD/CGC and power-gating transitions, timeout/recovery paths, and JPEG/address-config smoke tests where supported.
