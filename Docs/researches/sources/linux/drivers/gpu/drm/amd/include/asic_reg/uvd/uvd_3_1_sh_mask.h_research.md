# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/uvd/uvd_3_1_sh_mask.h

## Purpose

This UVD 3.1 field-layout header defines masks and shifts for the registers listed in `uvd_3_1_d.h`. It supports low-level AMDGPU video decode code by describing how to pack and decode semaphore requests, VCPU commands, decode address configuration, clock-gating state, memory-interface controls, ring-buffer fields, status bits, timeout controls, and power-gating registers.

## Important APIs/Data Structures

The exported API is a large set of `UVD_*__FIELD_MASK` and `UVD_*__FIELD__SHIFT` macros.

- Semaphore fields include address parts, request command, write phase, mode, VMID enable, and VMID.
- VCPU communication fields include command send/source bits and full-width data payloads.
- Address configuration fields cover pipes, pipe interleave, bank interleave, shader engines, shader-engine tile size, GPU count, multi-GPU tile size, row size, and lower-pipe count across UDEC DB/DBW paths.
- Clock-gating and memory power fields cover CGC gate/status/control bits for SYS, UDEC subblocks, LMI, MPC, VCPU, SCPU, and related memories.
- LMI/MIF fields cover address extension, cache control, swap control, read/write clean masks, write-clean timer, stall/idle status, and address config.
- RBC fields cover indirect buffer base/size, ring base, read/write pointers, pointer address, ring size, write-pointer polling, and ring enable.
- Status, soft reset, master interrupt, semaphore timeout, context ID, PGFSM, and power status fields expose control and diagnostic state.

## Control Flow

There is no executable control flow. External UVD code uses these masks during firmware boot, ring setup, decode submission, and recovery. Typical flows set address-config fields, enable engine and VCPU operation, configure ring-buffer registers, send commands through GP/VCPU fields, then poll or handle status, interrupt, timeout, and power fields.

## Dependencies

The header has no direct includes. Correct use depends on pairing with `uvd_3_1_d.h`, preserving reserved bits during read-modify-write operations, and using the proper register width for full 32-bit fields. Firmware protocols define the meaning of command payloads beyond what these masks encode.

## Integration Points

The masks integrate with video decode initialization, command submission, memory tiling/address setup, VMID-aware semaphore programming, clock/power management, and error recovery. Ring-buffer fields connect kernel queue management to UVD firmware, while status/timeout fields connect hardware progress to scheduler and reset decisions.

## Risks

The header provides field positions but no sequencing rules. Programming clock gates, soft reset, ring control, and VCPU start in the wrong order can hang the block. Full-width payload masks do not validate firmware command contents. Address-configuration fields must match the GPU memory layout; mismatches can corrupt decode surfaces or make firmware read the wrong buffers. Indexed register fields must be accessed through the matching indirect path.

## Test/Build Signals

Compile coverage checks macro syntax and references. Runtime validation should include UVD 3.1 firmware boot, ring-buffer command execution, decode completion, semaphore timeout behavior, power-gating transitions, soft-reset recovery, and address-configuration correctness with tiled and linear video buffers.
