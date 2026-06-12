# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/vce/vce_3_0_d.h

## Purpose

This header defines VCE 3.0 register address constants for AMDGPU video encoding hardware. It extends the VCE 2.0-style map with VCE 3.0-specific ring-buffer and clock-gating coverage while preserving the `mmVCE_*` generated register naming convention.

## Important APIs/Data Structures

- Header guard: `VCE_3_0_D_H`.
- The API is a set of `mmVCE_*` register-offset macros.
- Core status, VCPU control, VCPU cache offset/size, soft-reset, ring-buffer, and clock-gating registers are present.
- VCE 3.0 adds a third ring-buffer group: `mmVCE_RB_BASE_LO3`, `mmVCE_RB_BASE_HI3`, `mmVCE_RB_SIZE3`, `mmVCE_RB_RPTR3`, and `mmVCE_RB_WPTR3`.
- UENC registers include `mmVCE_UENC_CLOCK_GATING_2` in addition to first-generation UENC clock-gating registers.
- Interrupt registers are at `0x8540` and `0x8541`, with status and ack sharing `0x8541`.
- LMI/cache registers occupy the `0x8597` through `0x85bd` range.

## Control Flow

The header has no executable logic. Runtime flows in the driver select these offsets to initialize VCE 3.0, configure ring buffers, manage clocks, program LMI/cache registers, submit encode commands, and service interrupts.

## Dependencies

This header has no includes. It is paired with `vce_3_0_sh_mask.h` for field layouts. It depends on AMDGPU generation-selection logic to include the correct register map for VCE 3.0 hardware rather than VCE 2.0 or VCE 4.0.

## Integration Points

The file integrates with VCE 3.0 firmware bring-up, command submission over up to three rings, LMI/cache setup, UENC clock gating, and trap interrupt handling. The extra third-ring register group is the major integration difference from VCE 2.0.

## Risks

- VCE 3.0 includes more ring-buffer registers than VCE 2.0; shared code must guard third-ring usage by hardware generation.
- LMI and interrupt offsets differ from earlier VCE generations, so the correct address header must be selected before register access.
- Status and ack register aliasing requires careful read/write use.
- Register constants do not encode access width, ordering requirements, or allowed values; those remain consumer responsibilities.

## Test/Build Signals

Build coverage is successful compilation of VCE 3.0 consumers. Runtime validation comes from VCPU/firmware bring-up, initialization and use of all configured ring buffers, correct UENC clock-gating behavior, interrupt acknowledgement, and successful encode workloads on VCE 3.0 ASICs.
