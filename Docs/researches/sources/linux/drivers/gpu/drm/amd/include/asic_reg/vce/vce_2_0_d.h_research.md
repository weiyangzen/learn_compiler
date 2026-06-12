# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/vce/vce_2_0_d.h

## Purpose

This header defines VCE 2.0 register address constants for AMDGPU video encoding hardware. It provides the `mmVCE_*` offsets used by driver code to access VCE 2.0 control, ring-buffer, interrupt, clock-gating, LMI, and cache registers.

## Important APIs/Data Structures

- Header guard: `VCE_2_0_D_H`.
- The API is a flat macro list of `mmVCE_*` register offsets.
- Core registers include `mmVCE_STATUS`, `mmVCE_VCPU_CNTL`, `mmVCE_SOFT_RESET`, and the VCPU cache offset/size triplet.
- Ring-buffer support includes two queues: base low/high, size, read pointer, and write pointer for the primary and `*2` rings.
- Clock-gating and UENC registers include `mmVCE_CLOCK_GATING_A`, `mmVCE_CLOCK_GATING_B`, `mmVCE_CGTT_CLK_OVERRIDE`, `mmVCE_UENC_CLOCK_GATING`, `mmVCE_UENC_REG_CLOCK_GATING`, and `mmVCE_UENC_DMA_DCLK_CTRL`.
- Interrupt registers are placed at `0x84c0` and `0x84c1`, with status and ack sharing `0x84c1`.
- LMI/cache registers occupy the `0x8517` through `0x853d` range, including `mmVCE_LMI_SWAP_CNTL2` and `mmVCE_LMI_SWAP_CNTL3`.

## Control Flow

This header has no runtime control flow. AMDGPU code consumes these constants during VCE 2.0 initialization and operation, generally programming VCPU/cache state first, configuring LMI and ring buffers, enabling interrupts and clocks, then submitting work through ring-buffer write pointers and polling status.

## Dependencies

There are no direct includes. The register addresses are paired with `vce_2_0_sh_mask.h` field definitions. Consumers also depend on AMDGPU register read/write helpers that interpret `mm...` constants in the active register aperture.

## Integration Points

The file connects VCE 2.0 driver paths to hardware blocks for encoder command submission, memory-interface configuration, clock management, VCPU cache mapping, and interrupt handling. It is part of the generation-specific ASIC register set and should be selected only for hardware using this VCE 2.0 map.

## Risks

- Several offsets moved from VCE 1.0, especially interrupt and LMI registers. Reusing VCE 1.0 constants on VCE 2.0 hardware would misaddress registers.
- Status and ack share an offset, requiring correct read/write semantics in consumers.
- The register list has only two ring buffers; code shared with VCE 3.0 must not assume a third ring exists when using this header.
- `mmVCE_CGTT_CLK_OVERRIDE` appears in this address header without matching field macros in the corresponding shift/mask file, so consumers need another definition source or whole-register semantics.

## Test/Build Signals

Build validation is successful compilation of VCE 2.0-specific paths. Runtime signals include working firmware/VCPU bring-up, correct LMI cache mapping, successful ring-buffer submission on both rings, interrupt status/ack behavior, clock-gating transitions, and video encode tests on VCE 2.0 ASICs.
