# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c

## Purpose

This file implements NBIO 7.7 callbacks for BIF0/PF0-oriented hardware: HDP remap, revision and memory-size reads, CSDMA/VCN/IH doorbells, doorbell aperture and self-ring aperture setup, interrupt-host setup, HDP and PCIe offset reporting, initialization quirks, BIF clock-gating/light-sleep control, and MMIO remap setup.

## Important APIs/Data Structures

- `const struct amdgpu_nbio_funcs nbio_v7_7_funcs`: exported NBIO operations.
- `const struct nbio_hdp_flush_reg nbio_v7_7_hdp_flush_reg`: PF0 HDP flush masks.
- Doorbell callbacks for CSDMA, VCN0, and IH doorbells.
- Clock-gating callbacks using `regBIF0_CPM_CONTROL`, `regBIF0_PCIE_CNTL2`, and `regBIF0_PCIE_TX_POWER_CTRL_1`.
- `nbio_v7_7_init_registers()`: programs `regBIF0_PCIE_MST_CTRL_3` and clears a strap bit for IP 7.7.0.

## Control Flow

Common setup calls through `nbio_v7_7_funcs`. Doorbell helpers program range offset and size fields and disable by clearing size. Initialization writes max-read-request fields, then conditionally clears bit 23 in `regRCC_DEV0_EPF5_STRAP4` for NBIO IP 7.7.0. Clock-gating and light-sleep paths return early if the relevant support flag is not present, otherwise set or clear BIF0 control bits.

## Dependencies

- Includes `amdgpu.h`, `nbio_v7_7.h`, NBIO 7.7 offsets/masks, and KFD ioctl definitions.
- Uses SOC15, PCIe-port, and field macros.
- Depends on SR-IOV checks, `PAGE_SIZE`, KFD HDP remap constants, and common clock-gating flags.

## Integration Points

- Installed into `adev->nbio.funcs` for NBIO 7.7 devices.
- Supplies HDP flush masks and PF0 flush offsets.
- Provides PCIe indirect and port indirect offsets to common register access code.
- Supports common SDMA/VCN/IH doorbell and clock-gating setup.

## Risks

- Header declares `nbio_v7_7_ras_funcs`, but this C file does not define that symbol in the listed source snapshot.
- The SDMA disable path uses `GDC0_BIF_SDMA0_DOORBELL_RANGE` field names while the enable path uses `GDC0_BIF_CSDMA_DOORBELL_RANGE`; mask compatibility is assumed.
- Clock-gating callbacks return immediately if the support flag is absent, including disable calls.
- Only VCN0 appears to be programmed; callers passing multiple VCN instances must match this hardware expectation.

## Test/Build Signals

- Build/link should verify whether `nbio_v7_7_ras_funcs` is defined elsewhere in the complete build.
- Doorbell tests should cover CSDMA disable/enable, VCN0, and IH ranges.
- Clock-gating tests should verify BIF0 CPM, PCIE_CNTL2, and TX_POWER_CTRL_1 changes.
- IP 7.7.0 initialization should verify strap bit clearing.
