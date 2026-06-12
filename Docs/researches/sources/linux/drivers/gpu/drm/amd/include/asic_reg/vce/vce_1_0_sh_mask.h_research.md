# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/vce/vce_1_0_sh_mask.h

## Purpose

This header defines VCE 1.0 register field masks and shifts. It is used with `vce_1_0_d.h` so AMDGPU code can pack values into VCE encoder registers and decode status fields without hard-coding bit positions.

## Important APIs/Data Structures

- Header guard: `VCE_1_0_SH_MASK_H`.
- The exported API is the `VCE_*__FIELD_MASK` and `VCE_*__FIELD__SHIFT` macro set.
- Status fields include `VCE_STATUS__JOB_BUSY`, `VCE_STATUS__VCPU_REPORT`, and `VCE_STATUS__UENC_BUSY`.
- VCPU control fields include `VCE_VCPU_CNTL__CLK_EN` and `VCE_VCPU_CNTL__RBBM_SOFT_RESET`.
- Ring-buffer fields cover primary and secondary RB base, size, read pointer, and write pointer registers; low base fields are shifted by `0x6`, while size/pointer fields are shifted by `0x4`.
- LMI/cache fields include VCPU cache enable, coherency enable, 40-bit BAR, and MC swap controls.
- Interrupt fields define the trap interrupt enable/status/ack bit at mask `0x00000008L`.
- Firmware status masks include busy, pass, and done fields in `VCE_FW_REG_STATUS`.

## Control Flow

The file has no runtime branches. It supports read/modify/write flows in consumers: mask out old field bits, shift a new value into position, write the register, or shift masked status bits back to logical values. The ordering of reset, cache, interrupt, and ring-buffer operations is supplied by the driver code that includes this header.

## Dependencies

There are no direct includes. This file depends on `vce_1_0_d.h` for register addresses and on AMDGPU helper macros or inline code that use the common generated naming pattern. It also depends on VCE 1.0 hardware semantics for the meaning of each bitfield.

## Integration Points

The masks integrate with VCE 1.0 firmware bring-up, VCPU cache programming, ring-buffer setup, clock/soft-reset handling, LMI coherency and byte-swap configuration, and trap interrupt handling. The firmware status bits are integration points for code that waits for or verifies secure firmware activity.

## Risks

- These masks are generation-specific. Some fields exist in later VCE generations with different address placement or expanded coverage.
- Reset and clock-enable fields sit in control registers where an incorrect read/modify/write can stop the encoder or leave it held in reset.
- Ring-buffer alignment is encoded in the low-base shift; failing to align addresses to the expected boundary can produce truncated base addresses.
- Firmware status field naming is sparse compared with later UVD/VCE files, so consumers must not assume richer failure-detail bits are present.

## Test/Build Signals

The build signal is successful compilation of VCE 1.0 register manipulation code. Runtime signals include VCPU clock enable, firmware status reaching done/pass, stable ring-buffer pointer updates, trap interrupt handling, and successful encode command execution on VCE 1.0 hardware.
