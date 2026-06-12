# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c

## Purpose

This file implements the NBIO 2.3 callback table for Navi-family common hardware services: HDP register remapping, revision and memory-size reads, memory-controller access enablement, SDMA/VCN/IH doorbell ranges, interrupt-host control, clock-gating and light-sleep control, ASPM/LTR programming, PCIe workarounds, doorbell interrupt clearing, and MMIO remap setup.

## Important APIs/Data Structures

- `const struct amdgpu_nbio_funcs nbio_v2_3_funcs`: exported operations table.
- `const struct nbio_hdp_flush_reg nbio_v2_3_hdp_flush_reg`: CP and SDMA HDP flush done masks.
- `nbio_v2_3_enable_aspm()`, `nbio_v2_3_program_aspm()`, and `nbio_v2_3_program_ltr()`: PCIe power-management helpers.
- `nbio_v2_3_apply_lc_spc_mode_wa()` and `nbio_v2_3_apply_l1_link_width_reconfig_wa()`: Navi-specific PCIe link workarounds.
- `nbio_v2_3_clear_doorbell_interrupt()`: clears stale doorbell interrupt status for NBIO IP 3.3.0 when the ring is disabled.

## Control Flow

Common NV initialization calls through `nbio_v2_3_funcs`. Setup first selects an MMIO remap offset, then hardware init can program PCIe request-size fields, apply link workarounds, program ASPM, remap HDP flush registers, and enable doorbells. Doorbell range helpers choose SDMA0-3 or MMSCH0-1 registers based on the instance and either program offset/size or clear size to disable.

Clock-gating callbacks check `adev->cg_flags` before modifying PCIe/CPM control bits. ASPM programming temporarily disables link power states, sets straps and LTR capability state, writes LTR latency, configures power-down behavior, optionally programs LTR, then restores link inactivity values. Revision ID returns zero in SR-IOV VF mode because the strap register can read as all ones.

## Dependencies

- Includes `amdgpu.h`, `nbio_v2_3.h`, NBIO 2.3 default/offset/mask headers, KFD ioctl definitions, Linux device, and PCI headers.
- Uses direct SOC15 and PCIe register access macros: `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE`, `WREG32_PCIE`, `RREG32`, and `WREG32`.
- Depends on `dev_is_removable`, PCI LTR state in `adev->pdev`, SR-IOV checks, and ASIC type constants for Navi workarounds.
- Uses KFD remap offsets for HDP flush controls.

## Integration Points

- Installed into `adev->nbio.funcs` for NBIO 2.3 devices and consumed by NV common init, HDP flush code, doorbell setup, and clock-gating code.
- `enable_aspm` is called by stable-pstate transitions in `nv.c`.
- `program_aspm`, `apply_lc_spc_mode_wa`, `apply_l1_link_width_reconfig_wa`, and `clear_doorbell_interrupt` are optional callbacks used only when present.
- Doorbell and HDP remap callbacks integrate with KFD and interrupt-ring setup.

## Risks

- PCIe ASPM/LTR programming is highly sequence-sensitive and uses hard-coded latency and inactivity values.
- The source snapshot shows a duplicated `uint32_t def, data;` declaration in `nbio_v2_3_update_medium_grain_light_sleep`, which is a likely compile-time issue.
- Doorbell range selection treats any SDMA instance greater than two as SDMA3, so callers must pass valid instance IDs.
- SR-IOV VF revision behavior intentionally hides strap values; wrong mode detection would affect external revision mapping.
- Workarounds are ASIC/IP-version-specific and can regress unrelated chips if version checks are broadened incorrectly.

## Test/Build Signals

- Build should validate NBIO 2.3 register masks, PCI helper availability, and absence of duplicate declarations.
- Navi10/Navi12 PCIe link tests should cover x4 SPC mode and L1 link-width reconfiguration paths.
- SR-IOV VF tests should confirm revision ID is forced to zero and HDP remap falls back to VF flush registers.
- Clock-gating tests should verify `AMD_CG_SUPPORT_BIF_MGCG` and `AMD_CG_SUPPORT_BIF_LS` flags are reflected in hardware state.
- Doorbell interrupt tests for IP 3.3.0 should verify stale status is cleared when the BIF ring is disabled.
