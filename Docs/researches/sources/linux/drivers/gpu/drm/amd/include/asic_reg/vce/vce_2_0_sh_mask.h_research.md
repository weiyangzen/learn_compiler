# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/vce/vce_2_0_sh_mask.h

## Purpose

This header defines field masks and shifts for VCE 2.0 registers. It lets AMDGPU code manipulate VCE 2.0 status, VCPU, ring-buffer, interrupt, LMI, cache, and swap-control fields while using `vce_2_0_d.h` for register addresses.

## Important APIs/Data Structures

- Header guard: `VCE_2_0_SH_MASK_H`.
- The exported API is a macro table of `VCE_*__FIELD_MASK` and `VCE_*__FIELD__SHIFT` definitions.
- `VCE_STATUS` fields expose job busy, VCPU report, and UENC busy bits.
- `VCE_VCPU_CNTL` exposes clock enable and RBBM soft reset.
- VCPU cache offset and size fields cover cache regions 0 through 2.
- Ring-buffer field macros cover primary and secondary base, size, read pointer, and write pointer registers.
- `VCE_SYS_INT_*` macros cover the trap interrupt enable, status, and acknowledgement bit.
- LMI fields cover 40-bit cache BAR, UMC stall, coherency enable, VCPU read/write MC swap, CID swap, and added `VCE_LMI_SWAP_CNTL2/3` CID swap fields.

## Control Flow

There is no direct control flow. The macros support consumer-side control flows such as enabling VCPU clocks, programming cache offsets/sizes, setting ring base and pointer fields, enabling trap interrupts, and setting LMI coherency/swap behavior through read/modify/write operations.

## Dependencies

The header has no includes. It depends on `vce_2_0_d.h` for matching register addresses and on AMDGPU register helpers that follow generated field macro conventions. It also depends on VCE 2.0-specific hardware semantics; these masks should not be assumed valid for VCE 1.0 or VCE 3.0 without comparison.

## Integration Points

This file integrates with VCE 2.0 initialization, ring-buffer submission, memory byte-swap programming, interrupt setup, and VCPU cache configuration. The LMI swap-control additions integrate with memory-client ID handling that is not present in the same form in VCE 1.0.

## Risks

- The field set is close to VCE 1.0 but not identical. Mechanical sharing across generations can miss `VCE_LMI_SWAP_CNTL2/3` or use the wrong offsets.
- Ring-buffer low address masks drop low address bits by design; unaligned buffers will be truncated.
- The shift/mask header cannot enforce valid field values. Oversized values must be range-checked by consumers before shifting.
- Incorrect interrupt bit handling can leave trap interrupts disabled or uncleared.

## Test/Build Signals

Compile-time validation is successful inclusion by VCE 2.0 code. Runtime signals include ring-buffer pointer movement, VCPU clock/reset sequencing, correct cache and LMI programming, trap interrupt delivery and acknowledgement, and successful encode workloads on VCE 2.0 hardware.
