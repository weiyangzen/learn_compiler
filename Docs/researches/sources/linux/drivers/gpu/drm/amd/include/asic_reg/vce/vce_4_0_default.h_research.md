# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/vce/vce_4_0_default.h

## Purpose

This header defines reset/default values for VCE 4.0 registers. It is the default-value companion to `vce_4_0_offset.h` and `vce_4_0_sh_mask.h`, giving AMDGPU code and register-validation tooling known initial values for VCE 4.0 hardware blocks.

## Important APIs/Data Structures

- Header guard: `_vce_4_0_DEFAULT_HEADER`.
- The exported API is a table of `mmVCE_*_DEFAULT` macros.
- Address blocks include `vce0_vce_dec`, `vce0_ctl_dec`, `vce0_vce_sclk_dec`, `vce0_mmsch_dec`, and `vce0_vce_rb_pg_dec`.
- Most ring-buffer, cache, interrupt, MMSCH virtual-function, and BAR defaults are zero.
- Notable nonzero defaults include `mmVCE_VCPU_CNTL_DEFAULT` as `0x00200000`, `mmVCE_SOFT_RESET_DEFAULT` as `0x00000001`, `mmVCE_RB_ARB_CTRL_DEFAULT` as `0x00010000`, `mmVCE_CLOCK_GATING_A_DEFAULT` as `0x00000040`, `mmVCE_CLOCK_GATING_B_DEFAULT` as `0x01ef0100`, `mmVCE_UENC_CLOCK_GATING_DEFAULT` as `0xffc00040`, `mmVCE_UENC_REG_CLOCK_GATING_DEFAULT` as `0x000007ff`, `mmVCE_UENC_CLOCK_GATING_2_DEFAULT` as `0x00010000`, `mmVCE_LMI_CTRL_DEFAULT` as `0x00104000`, and `mmVCE_LMI_STATUS_DEFAULT` as `0x00003f7f`.
- VCE 4.0 covers VCPU cache offset/size regions 0 through 8 and separate 64-bit and 40-bit cache BAR registers 0 through 7.

## Control Flow

There is no executable control flow. Consumers use these constants as static reset-state expectations or as values to restore during initialization, diagnostics, or register-table validation. Any runtime sequencing is outside this header.

## Dependencies

The file has no includes. It depends on one-to-one naming consistency with VCE 4.0 offset and shift/mask headers. It also depends on hardware reset behavior matching the generated defaults.

## Integration Points

The defaults integrate with ASIC bring-up, register initialization tables, debug dumps, and tests that compare observed register values against expected reset states. The MMSCH VF defaults connect VCE 4.0 virtualization/scheduler register state to the same generated register-description family.

## Risks

- Defaults are generation-specific. Applying VCE 4.0 reset assumptions to VCE 1.0 through 3.0 can lead to incorrect initialization or diagnostics.
- Nonzero clock-gating and soft-reset defaults are semantically important; treating all defaults as zero would hide required initial state.
- Default values alone do not indicate which bits are writable, read-only, sticky, or write-one-to-clear.
- Register default mismatches can indicate either a bad table or hardware/firmware side effects that ran before the dump.

## Test/Build Signals

Build validation is successful inclusion wherever VCE 4.0 default macros are referenced. Runtime or lab validation comes from reset register dumps matching defaults before driver mutation, successful initialization from reset state, and diagnostics that compare offset/default/sh_mask tables without missing macros.
