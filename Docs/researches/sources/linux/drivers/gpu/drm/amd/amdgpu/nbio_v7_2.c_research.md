# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c

## Purpose

This file implements NBIO 7.2 callbacks for HDP remapping, revision and memory access, SDMA/VCN/IH doorbell ranges through PCIe-port registers, doorbell apertures, interrupt-host setup, BIF clock-gating/light-sleep control, initialization quirks for related 7.2/7.3/7.5 IPs, and MMIO remap setup.

## Important APIs/Data Structures

- `const struct amdgpu_nbio_funcs nbio_v7_2_funcs`: exported operation table.
- `const struct nbio_hdp_flush_reg nbio_v7_2_hdp_flush_reg`: PF0 HDP flush masks.
- `nbio_v7_2_get_pcie_port_index_offset()` and `nbio_v7_2_get_pcie_port_data_offset()`: PCIe port indirect register offsets.
- Doorbell helpers for GDC0 SDMA, VCN0, and IH ranges.
- YC/related IP local register definitions for alternate strap, FB enable, PCIe master control, and TX power controls.

## Control Flow

Callbacks are selected through `nbio_v7_2_funcs`. Revision and FB-enable paths switch on NBIO IP versions 7.2.1, 7.3.0, and 7.5.0 to use alternate YC-style registers; otherwise they use the default register names. Doorbell functions read PCIe-port registers, set offsets and sizes, and write them back.

Initialization switches on IP version to program max-read-request bits through either `regBIF1_PCIE_MST_CTRL_3` or `regPCIE_CONFIG_CNTL`, then clears soft-reset strap bits for selected 7.3.0 and 7.5.1 variants. Light-sleep similarly uses alternate TX power control registers for the YC-related IPs.

## Dependencies

- Includes `amdgpu.h`, `nbio_v7_2.h`, NBIO 7.2 offsets/masks, and KFD ioctl definitions.
- Uses SOC15 and PCIe-port access macros.
- Depends on `amdgpu_ip_version`, `IP_VERSION`, SR-IOV checks, KFD remap constants, and BIF clock-gating flags.

## Integration Points

- Installed into `adev->nbio.funcs` for NBIO 7.2-related devices.
- Provides PCIe data/index and PCIe-port data/index offsets to common indirect access code.
- Supplies HDP flush masks and remap addresses to HDP/KFD paths.
- Coordinates with SDMA, VCN, and IH initialization through doorbell callbacks.

## Risks

- Several IP-version branches group 7.2.1, 7.3.0, and 7.5.0; an omitted related revision could read or write the wrong register.
- SDMA and VCN doorbell callbacks ignore the `instance` argument and program only one GDC0 range.
- Light-sleep reporting checks only `regPCIE_CNTL2`, while some variants also program `regBIF1_PCIE_TX_POWER_CTRL_1`.
- No RAS object is exported for this generation in the listed files.

## Test/Build Signals

- Build should validate local YC register definitions and NBIO 7.2 masks.
- Hardware tests should cover revision/FB-enable paths for default and YC-related IP versions.
- Doorbell tests should verify PCIe-port access reaches GDC0 SDMA, VCN0, and IH registers.
- Clock-gating tests should confirm both PCIE_CNTL2 and TX_POWER_CTRL_1 changes on the alternate path.
