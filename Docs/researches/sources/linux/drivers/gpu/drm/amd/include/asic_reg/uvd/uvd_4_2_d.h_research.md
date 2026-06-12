# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/uvd/uvd_4_2_d.h

## Purpose

This UVD 4.2 address header maps Unified Video Decoder registers to symbolic constants. It is used by AMDGPU UVD code to configure semaphores, VCPU/firmware communication, decode address formats, memory-interface behavior, clock and power gating, ring-buffer command submission, and fault/status handling for the 4.2 register layout.

## Important APIs/Data Structures

The header defines preprocessor macros under `UVD_4_2_D_H`.

- Direct `mmUVD_*` registers include semaphore address/command, GP/VCPU command/data, engine control, UDEC address configs, CGC controls/status, LMI controls, MPC controls, VCPU cache regions, soft reset, RBC ring/IB registers, status, timeout controls, and context ID.
- Indexed `ixUVD_*` registers include LMI cache/swap/address-extension controls, CGC memory/control registers, and MIF current/reference/reconstructed address configurations.
- VCPU cache offsets are placed at `0x3D82..0x3D87`, matching the UVD 3.1 style in this subset rather than the 4.0 cache placement.

## Control Flow

The file has no runtime flow. It supports external UVD sequences: initialize memory addressing and LMI, configure firmware cache regions, start the engine/VCPU, program ring and indirect-buffer registers, submit decode work, then monitor status and timeout registers.

## Dependencies

There are no direct includes. Correct use depends on `uvd_4_2_sh_mask.h`, AMDGPU direct and indexed register-access helpers, and UVD firmware command definitions outside this file.

## Integration Points

The address constants integrate with UVD 4.2 firmware boot, decode job scheduling, ring-buffer management, semaphore synchronization, clock/power gating, and reset/recovery. The `ixUVD_MIF_*` registers connect the decoder's memory-interface configuration to GPU surface layouts.

## Risks

The UVD 4.2 macro surface resembles 3.1 and 4.0, but offsets are not universally interchangeable. Using 4.0 cache offsets or the wrong mask header can break VCPU cache programming. Indexed constants must be routed through the correct indirect access path. Register-order requirements are not visible in this data-only header and must be handled by the driver.

## Test/Build Signals

Build signals are successful inclusion by UVD 4.2-specific paths. Runtime validation should cover firmware startup, VCPU cache programming, ring-buffer progress, decode completion, semaphore timeout behavior, clock/power-gating transitions, and soft-reset recovery.
