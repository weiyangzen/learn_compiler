# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/vce/vce_1_0_d.h

## Purpose

This header defines VCE 1.0 register address constants for AMDGPU video encoding hardware. It is the address companion to `vce_1_0_sh_mask.h`: consumers use the `mmVCE_*` macros here to address registers and the shift/mask header to interpret or update fields.

## Important APIs/Data Structures

- Header guard: `VCE_1_0_D_H`.
- The exported API is a set of `#define mmVCE_*` register offsets.
- Core control/status registers include `mmVCE_STATUS`, `mmVCE_VCPU_CNTL`, `mmVCE_SOFT_RESET`, and `mmVCE_FW_REG_STATUS`.
- Ring-buffer registers include two queues: `mmVCE_RB_BASE_LO/HI`, `mmVCE_RB_SIZE`, `mmVCE_RB_RPTR`, `mmVCE_RB_WPTR`, and the `*2` variants.
- VCPU cache programming uses `mmVCE_LMI_VCPU_CACHE_40BIT_BAR`, `mmVCE_VCPU_CACHE_OFFSET0..2`, and `mmVCE_VCPU_CACHE_SIZE0..2`.
- LMI and memory-swap registers include `mmVCE_LMI_CTRL`, `mmVCE_LMI_CTRL2`, `mmVCE_LMI_CACHE_CTRL`, `mmVCE_LMI_SWAP_CNTL`, and `mmVCE_LMI_SWAP_CNTL1`.
- Interrupt registers are `mmVCE_SYS_INT_EN`, `mmVCE_SYS_INT_STATUS`, and `mmVCE_SYS_INT_ACK`; status and ack intentionally share address `0x8341`.
- Firmware-related registers include `mmVCE_LMI_FW_START_KEYSEL`, `mmVCE_LMI_FW_PERIODIC_CTRL`, and `mmVCE_FW_REG_STATUS`.

## Control Flow

There is no executable control flow. Driver initialization and command-submission code chooses these constants when reading or writing VCE registers. Typical consumer flow is to reset/enable the VCPU, configure cache and LMI registers, program ring buffers, enable interrupts, submit work through write pointers, and poll status/firmware fields.

## Dependencies

The header has no direct includes. It depends on `vce_1_0_sh_mask.h` for bitfield definitions and on AMDGPU register access helpers that accept `mm...` register constants. It is version-specific; offsets should not be reused for later VCE generations without checking that generation's address header.

## Integration Points

This file integrates AMDGPU VCE 1.0 code with the hardware register map for encoder initialization, firmware validation, memory-interface setup, ring-buffer management, clock gating, and interrupt handling. The `mmVCE_UENC_*` registers connect encoder sub-block clock management to the broader VCE setup path.

## Risks

- VCE 1.0 offsets differ from VCE 2.0 and 3.0 for several LMI, interrupt, and UENC registers; using a later-generation offset header with this hardware would silently target wrong registers.
- `mmVCE_SYS_INT_STATUS` and `mmVCE_SYS_INT_ACK` alias the same address, so consumers must know whether a read or write has status or acknowledgement semantics.
- The file exposes only raw constants. Address/value mistakes are not caught by the compiler when macro names remain valid.
- Firmware status register use depends on paired masks from the shift/mask header; polling the wrong field can misreport authentication or bring-up state.

## Test/Build Signals

Build coverage is successful compilation of VCE 1.0 consumers referencing these `mmVCE_*` symbols. Runtime validation comes from firmware load/pass status, VCPU cache setup, successful ring-buffer write/read pointer movement, interrupt acknowledgement, and hardware encode tests on ASICs using the VCE 1.0 register map.
