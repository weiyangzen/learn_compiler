# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c

## Purpose

This file implements NBIO 7.0 callbacks for HDP remapping, memory and revision access, SDMA/VCN/IH doorbell range setup, interrupt-host control, SYSHUB-aware medium-grain clock gating, light-sleep control, initialization quirks, and MMIO remap setup.

## Important APIs/Data Structures

- `const struct amdgpu_nbio_funcs nbio_v7_0_funcs`: exported NBIO operation table.
- `const struct nbio_hdp_flush_reg nbio_v7_0_hdp_flush_reg`: HDP flush masks using `GPU_HDP_FLUSH_DONE` fields.
- `nbio_7_0_read_syshub_ind_mmr()` and `nbio_7_0_write_syshub_ind_mmr()`: indirect SYSHUB register access helpers.
- Doorbell helpers for SDMA, VCN, IH, and aperture programming.
- `nbio_v7_0_init_registers()`: IP-version-specific strap adjustment for IP 2.5.0.

## Control Flow

Generic NBIO calls enter through `nbio_v7_0_funcs`. Doorbell functions update SDMA0/1, VCN MMSCH0, and IH range registers by setting offsets and sizes or clearing size. Clock-gating updates PCIe LCLK MGCG and two SYSHUB MGCG controls, using indirect SYSHUB index/data registers for SOCCLK and SHUBCLK. Light-sleep updates PCIe memory light-sleep bits according to `AMD_CG_SUPPORT_BIF_LS`.

Initialization checks the NBIO IP version and clears bit 23 in `regRCC_DEV0_EPF6_STRAP4` only for IP 2.5.0. Register remapping uses a fixed MMIO hole for non-VF devices with 4K pages and otherwise points at the HDP coherency flush register.

## Dependencies

- Includes `amdgpu.h`, `nbio_v7_0.h`, NBIO 7.0 default/offset/mask/SMN headers, `vega10_enum.h`, and KFD ioctl definitions.
- Uses SOC15 and PCIe register macros plus SYSHUB indirect index/data registers.
- Depends on SR-IOV checks, `PAGE_SIZE`, KFD remap constants, and common clock-gating flags.

## Integration Points

- Installed into `adev->nbio.funcs` for devices using NBIO 7.0.
- Supplies HDP flush offsets/masks to shared flush code.
- Provides doorbell setup consumed by SDMA, VCN, and IH initialization.
- Works with common clock-gating state calls to reflect BIF MGCG/LS.

## Risks

- Self-ring doorbell aperture callback is empty, so common late-init code expecting self-ring setup must tolerate no hardware programming.
- SYSHUB indirect access must be serialized by caller context if concurrent users exist; the helper itself does not lock.
- The clock-gating state reader checks `smnCPM_CONTROL` while the updater manipulates `smnNBIF_MGCG_CTRL_LCLK` and SYSHUB registers, which may not fully mirror state.
- Version-specific strap clearing is narrow and could miss related IP versions.

## Test/Build Signals

- Build should resolve NBIO 7.0 SYSHUB constants and HDP flush masks.
- Doorbell tests should verify IH range size 2 and VCN MMSCH0 programming.
- Clock-gating tests should confirm LCLK, SOCCLK, and SHUBCLK bits change together.
- Initialization tests for IP 2.5.0 should verify bit 23 in `regRCC_DEV0_EPF6_STRAP4` is cleared.
