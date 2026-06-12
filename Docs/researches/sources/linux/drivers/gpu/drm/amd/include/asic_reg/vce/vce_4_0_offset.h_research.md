# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/vce/vce_4_0_offset.h

## Purpose

This header defines VCE 4.0 register offsets and base-index constants. It maps VCE 4.0 encoder, UENC, LMI/cache, MMSCH virtual-function, and hardware-version registers into the AMDGPU generated `mmVCE_*` register namespace.

## Important APIs/Data Structures

- Header guard: `_vce_4_0_OFFSET_HEADER`.
- Every register has a `mmVCE_*` offset macro and a matching `mmVCE_*_BASE_IDX` macro.
- All `_BASE_IDX` values in this file are `0`.
- Address blocks are documented with base addresses: `vce0_vce_dec` at `0x22000`, `vce0_ctl_dec` at `0x22780`, `vce0_vce_sclk_dec` at `0x23700`, `vce0_mmsch_dec` at `0x23b00`, and `vce0_vce_rb_pg_dec` at `0x23fa0`.
- Core VCE registers include status, VCPU control, VCPU cache offset/size regions 0 through 8, soft reset, three ring-buffer groups, RB arbitration, clock gating, and system interrupt registers.
- UENC control registers include `mmVCE_UENC_CLOCK_GATING`, `mmVCE_UENC_REG_CLOCK_GATING`, and `mmVCE_UENC_CLOCK_GATING_2`.
- LMI/cache registers include the legacy 40-bit BAR, LMI control/swap/cache registers, 64-bit cache BAR0..7, and 40-bit cache BAR0..7.
- MMSCH virtual-function registers describe VMID, context buffer, GPCOM buffer, and mailbox host/response state.
- `mmVCE_HW_VERSION` exposes the VCE hardware version/configuration register.

## Control Flow

The file has no runtime control flow. AMDGPU code uses these offsets during VCE 4.0 initialization and operation: set up VCPU cache regions, configure rings and LMI state, manage clocks/resets, exchange scheduler mailbox data, and query hardware version.

## Dependencies

There are no direct includes. This file depends on `vce_4_0_sh_mask.h` for field definitions and `vce_4_0_default.h` for reset/default values. It also depends on the register access layer honoring both the offset and `_BASE_IDX` macros.

## Integration Points

The offsets integrate VCE 4.0 driver code with video encode hardware, the UENC sub-block, LMI/cache programming, MMSCH virtualization/scheduler state, interrupts, and hardware identification. The larger VCPU cache and BAR ranges are important integration changes from older VCE generations.

## Risks

- VCE 4.0 uses smaller generated offsets plus `_BASE_IDX` values instead of the older direct-looking `0x8000`-range constants. Consumers must use the expected register-access convention.
- Older VCE 1/2/3 code has fewer VCPU cache regions and no MMSCH VF table; shared code must be generation-aware.
- All base indices are `0`; if an access path expects a different aperture, the wrong register space can be selected silently.
- `mmVCE_SYS_INT_ACK` and `mmVCE_SYS_INT_STATUS` share the same offset, so read and write semantics must be handled carefully.

## Test/Build Signals

Build signals are successful compilation of VCE 4.0-specific consumers. Runtime validation includes register dumps at the documented blocks, correct VCPU cache and ring setup, MMSCH mailbox operation, system interrupt enable/status/ack behavior, hardware-version reads, and successful encode workloads.
