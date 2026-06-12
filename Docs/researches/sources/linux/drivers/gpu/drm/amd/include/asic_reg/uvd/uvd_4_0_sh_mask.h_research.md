# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/uvd/uvd_4_0_sh_mask.h

## Purpose

This UVD 4.0 mask header defines bitfield shifts and masks for the UVD 4.0 register map. It is the field companion to `uvd_4_0_d.h`, covering clock and memory gating, semaphores, VCPU communication, address configuration, LMI/MIF controls, ring-buffer controller fields, status bits, soft reset, timeout controls, and power state.

## Important APIs/Data Structures

The file exports `UVD_*__FIELD_MASK` and `UVD_*__FIELD__SHIFT` macros.

- CGC fields control dynamic clock mode, per-block gate bits, status bits, memory light-sleep enables, delay timers, and dynamic ramp controls.
- Semaphore and GP/VCPU fields cover request commands, VMID, command-send/source bits, and full-width data payloads.
- UDEC address-config fields expose pipe, bank, shader-engine, GPU, row, and lower-pipe parameters for decode surfaces.
- LMI and MIF fields define address extensions, swap/cache controls, VM/clean/stall flags, and memory-interface address formats.
- RBC fields define indirect-buffer base/size, ring base, read/write pointers, write-pointer control, ring enable, size, and read-pointer address.
- Status, interrupt, context ID, timeout, soft-reset, PGFSM, and power-status fields expose operational and recovery state.

## Control Flow

No executable flow is present. Driver code applies these constants while sequencing UVD 4.0 initialization and runtime operation: set memory/address format fields, configure clock/power behavior, program VCPU cache/ring registers, issue firmware commands, and poll status or timeout fields.

## Dependencies

The header has no includes. Correct use depends on `uvd_4_0_d.h`, the AMDGPU UVD register-access layer, and firmware protocol definitions for command payloads. Callers must preserve reserved bits and use indirect access for fields belonging to indexed registers.

## Integration Points

The masks integrate with video decode queue setup, firmware mailbox communication, LMI memory mapping, VMID-aware semaphores, power management, and reset paths. UVD scheduler progress depends on correct RBC ring fields, while tiling/addressing correctness depends on the UDEC and MIF field values matching the surface layout.

## Risks

The file does not encode hardware sequencing, so incorrect ordering around soft reset, VCPU start, ring enable, or clock gating can hang UVD. Full-width data fields do not validate firmware command content. UVD 4.0's address map differs from some sibling generations, so using this field header with a different offset header can produce invalid behavior even if macro names look familiar.

## Test/Build Signals

Compile-time use verifies macro availability and syntax. Runtime validation should include UVD 4.0 firmware boot, command submission through the ring, semaphore and timeout handling, decode output correctness for expected tiling modes, clock/power-gating entry and exit, and recovery after soft reset.
