# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c

## Purpose

This file implements NBIO 6.1 support for Vega-era devices. It provides the generic NBIO callback table for HDP remapping, revision and memory-size reads, memory-controller access, SDMA/IH doorbells, interrupt-host setup, BIF clock-gating/light-sleep control, ASPM/LTR programming, PCIe initialization, and MMIO remap selection.

## Important APIs/Data Structures

- `const struct amdgpu_nbio_funcs nbio_v6_1_funcs`: exported callback table.
- `const struct nbio_hdp_flush_reg nbio_v6_1_hdp_flush_reg`: CP and SDMA HDP flush masks.
- `nbio_v6_1_program_aspm()` and `nbio_v6_1_program_ltr()`: PCIe power-management sequence under `CONFIG_PCIEASPM`.
- Doorbell helpers for SDMA and IH plus aperture/self-ring aperture programming.
- Clock-gating helpers for `AMD_CG_SUPPORT_BIF_MGCG` and `AMD_CG_SUPPORT_BIF_LS`.

## Control Flow

Generic callers invoke the function table during device setup and runtime power management. Initialization programs PCIe max-read-request behavior and disables CI slave ordering. Doorbell callbacks update range registers for SDMA0/1 and IH, while self-ring aperture programming writes the doorbell base and enables the aperture control.

Clock-gating and light-sleep callbacks read current PCIe/CPM control registers, set or clear groups of bits based on `enable` and `adev->cg_flags`, then write only on change. ASPM programming disables link inactivity, configures straps and LTR capability state, optionally programs LTR when the PCI path supports it, and restores final link timing values.

## Dependencies

- Includes `amdgpu.h`, `nbio_v6_1.h`, NBIO 6.1 default/offset/mask/SMN headers, `vega10_enum.h`, and KFD ioctl definitions.
- Uses SOC15 register access, PCIe indirect access, and field macros.
- Depends on `adev->pdev->ltr_path`, SR-IOV checks, KFD HDP remap constants, and common clock-gating flag definitions.

## Integration Points

- Installed into `adev->nbio.funcs` for NBIO 6.1 devices.
- Provides HDP flush offsets/masks to common HDP flush code.
- Supplies doorbell and interrupt control operations consumed by SDMA/IH setup.
- Called by common clock-gating and ASPM paths when the device advertises BIF support.

## Risks

- ASPM/LTR code writes hard-coded SMN addresses and latency values, so it is sensitive to IP-version drift.
- `nbio_v6_1_sdma_doorbell_range` treats any nonzero instance as SDMA1, so callers must validate instances.
- `enable_doorbell_selfring_aperture` writes aperture base only on enable, so base changes require a disable/enable or explicit reprogramming path.
- No RAS callbacks are exported from this generation in the listed file.

## Test/Build Signals

- Build should verify NBIO 6.1 SMN register constants and masks resolve.
- Hardware tests should cover SDMA0/SDMA1 doorbells, IH doorbell size 6, HDP flush masks, and memsize/revision reads.
- Power tests should validate BIF MGCG/LS flags and ASPM with and without LTR path support.
- SR-IOV tests should verify MMIO remap selects VF HDP coherency flush registers.
