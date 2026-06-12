# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_1_0_offset.h

## Purpose

This header defines VCN 1.0 register offsets and base-index constants for AMDGPU video decode/encode-related hardware using the UVD-named register blocks. It maps power-gating, JPEG, UDEC, LMI, ring-buffer, semaphore, context, clock-gating, MPC, VCPU, and status registers into `mmUVD_*` and `mmJPEG_*` macros.

## Important APIs/Data Structures

- Header guard: `_vcn_1_0_OFFSET_HEADER`.
- Every register has an offset macro and a paired `_BASE_IDX` macro.
- All `_BASE_IDX` values in this file are `1`, indicating this map uses a different base aperture convention than many VCE headers.
- Address blocks include `uvd_uvd_pg_dec` at `0x1fb00`, `uvd_uvdgendec` at `0x1fc00`, `uvd_uvdnpdec` at `0x20000`, and `uvd_uvddec` at `0x20c00`.
- Power-gating/DPG registers include `mmUVD_PGFSM_CONFIG`, `mmUVD_PGFSM_STATUS`, `mmUVD_POWER_STATUS`, `mmCC_UVD_HARVESTING`, `mmUVD_DPG_*`, and scratch registers.
- JPEG and no-power-decode registers include JPEG ring-buffer, address configuration, GPCOM, semaphore, UDEC address config, SUVD clock gating, VCPU cache BARs, and general scratch registers.
- Decode block registers include JRBC/RBC ring and indirect-buffer controls, LMI BAR/VMID state, context index/data, CGC gate/control/status, master/system interrupts, LMI control/swap/status, MPC controls, VCPU cache offset/size, VCPU control, soft reset, status, semaphore timeout controls, context IDs, wptr polling, and fourth ring-buffer registers.

## Control Flow

The file has no executable control flow. Consumers use these offsets in generation-specific VCN 1.0 paths to sequence power-gating, firmware/VCPU setup, JPEG/UVD ring initialization, LMI and memory mapping, interrupt configuration, command submission, and status polling.

## Dependencies

There are no direct includes. This header depends on matching VCN/UVD 1.0 shift/mask and default headers for field interpretation and reset values. It also depends on AMDGPU register access helpers respecting the `_BASE_IDX` value of `1` for all entries.

## Integration Points

The file integrates VCN 1.0 driver code with the legacy UVD register namespace used by this hardware. It is central to decode/JPEG command submission, dynamic power gating, clock gating, firmware communication through GPCOM/scratch registers, ring-buffer operation, semaphore timeouts, LMI address mapping, and interrupt routing.

## Risks

- The UVD naming in a VCN header can confuse generation selection; consumers must use the VCN 1.0 register map, not an older UVD-only map, when targeting this hardware.
- All base indices are `1`; code paths assuming base index `0` can silently address the wrong aperture.
- There are multiple ring families: JPEG rings, UVD RB rings, JRBC rings, RBC rings, and a fourth RB group. Mixing offsets between families can break command submission.
- Offset and mask headers must stay synchronized. For example, fields from `uvd_7_0_sh_mask.h` overlap conceptually with many `mmUVD_*` entries here but are not a complete substitute for VCN-specific field coverage.
- Status/timeout registers may be read or cleared by hardware/firmware side effects, so diagnostics must account for volatile state.

## Test/Build Signals

Build validation is successful compilation of VCN 1.0 code referencing these offset/base-index macros. Runtime signals include correct PGFSM/power-status transitions, successful firmware/VCPU initialization, working JPEG and decode ring submissions, interrupt delivery, LMI mapping, semaphore timeout behavior, and register dumps showing accesses in the base-index-1 aperture.
