# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/uvd/uvd_4_2_sh_mask.h

## Purpose

This UVD 4.2 field-layout header defines masks and shifts for the UVD 4.2 register map. It lets AMDGPU code configure and decode semaphore state, GP/VCPU firmware communication, UDEC address configuration, clock-gating controls, LMI/MIF memory-interface state, MPC controls, ring-buffer controller fields, status, timeout, reset, and power-gating fields.

## Important APIs/Data Structures

The exported interface is the generated macro pattern `UVD_REGISTER__FIELD_MASK` and `UVD_REGISTER__FIELD__SHIFT`.

- Semaphore fields describe split addresses, request command, phase, mode, VMID enable, and VMID.
- Firmware communication fields describe command-send/source and full-width GP data registers.
- Address configuration fields describe pipes, interleave sizes, shader engines, GPU count, tile size, row size, and lower-pipe count for UDEC paths.
- CGC fields describe clock-gate enables, mode bits, status bits, memory light-sleep controls, and dynamic ramp configuration.
- LMI/MIF fields cover address extension, swap/cache controls, clean/stall/status flags, and memory address layout.
- RBC fields cover ring and indirect-buffer base/size/pointers, write-pointer control, ring enable, and read-pointer address.
- Status and recovery fields cover master interrupt, context ID, soft reset, semaphore timeout controls, PGFSM configuration/readback, and power status.

## Control Flow

There is no runtime control flow. Consumers use these fields while executing the UVD 4.2 lifecycle: memory layout setup, clock/power setup, firmware/VCPU start, ring setup, decode command submission, status polling or interrupt handling, and reset if the block stops responding.

## Dependencies

The header has no includes and no types. It depends on `uvd_4_2_d.h` for register addresses and on the AMDGPU UVD implementation for ordering, reserved-bit preservation, and direct versus indexed register routing. Firmware payload meanings are outside the mask definitions.

## Integration Points

The masks are integrated into UVD command submission, firmware boot, VMID-aware synchronization, power management, surface tiling setup, and recovery paths. Ring-buffer fields are a central scheduler integration point, while LMI/MIF and UDEC address-config fields bridge kernel buffer layout with decoder hardware expectations.

## Risks

The header cannot prevent using fields with the wrong generation's offsets. Several fields control resets, clock gates, or ring enablement, so unsequenced writes can hang or wedge the decoder. Address-configuration mistakes can produce corrupted video surfaces. Full-width data fields and command fields need firmware-protocol validation outside this file.

## Test/Build Signals

Compile coverage validates macro presence and syntax. Runtime signals include firmware boot, successful ring submission, decode correctness across expected buffer layouts, semaphore timeout handling, clock/power-gating state transitions, and recovery after soft reset on UVD 4.2 hardware.
