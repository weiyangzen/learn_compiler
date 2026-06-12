# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_11.c

## Purpose

This file implements NBIO 7.11 callbacks for a BIF1-oriented register layout. It covers HDP remapping, revision and memory-size reads, SDMA/VPE/VCN/IH doorbells, doorbell aperture and self-ring aperture setup, interrupt-host control, HDP and PCIe offset reporting, initialization quirks, clock-gating/light-sleep control, and MMIO remap setup.

## Important APIs/Data Structures

- `const struct amdgpu_nbio_funcs nbio_v7_11_funcs`: exported NBIO operation table.
- `const struct nbio_hdp_flush_reg nbio_v7_11_hdp_flush_reg`: BIF PF1 HDP flush masks.
- `nbio_v7_11_vpe_doorbell_range()`: additional VPE/VPE1 doorbell programming callback.
- Doorbell helpers use PF1/BIF1 register names for self-ring and interrupt control.
- `MMIO_REG_HOLE_OFFSET 0x44000`: generation-specific MMIO remap hole.

## Control Flow

Generic callers enter through `nbio_v7_11_funcs`. Doorbell range callbacks program CSDMA, VPE/VPE1, VCN0/VCN1, and IH doorbell registers, usually through PCIe-port or SOC15 register access. Hardware initialization sets max-read-request bits and clears a strap bit for NBIO IP 7.11.0 through 7.11.4.

Clock-gating callbacks check `adev->cg_flags` and update BIF256/USB4 CPM control and PCIe light-sleep registers. `get_clockgating_state` reports flags by reading those same BIF256/USB4 controls. Remapping uses a fixed 0x44000 hole for non-VF 4K-page systems and a PF1 HDP coherency flush register otherwise.

## Dependencies

- Includes `amdgpu.h`, `nbio_v7_11.h`, NBIO 7.11 offsets/masks, and KFD ioctl definitions.
- Uses SOC15, PCIe-port, and field macros.
- Depends on NBIO IP version checks, SR-IOV checks, KFD remap constants, and BIF/USB4 register definitions.

## Integration Points

- Installed into `adev->nbio.funcs` for NBIO 7.11 hardware.
- Exposes VPE doorbell support through the optional `.vpe_doorbell_range` callback.
- Provides PF1 HDP flush masks and offsets to shared flush logic.
- Used by common NV-style hardware init for remap, doorbell aperture, and clock-gating state.

## Risks

- Header declares `nbio_v7_11_ras_funcs`, but this C file does not define a RAS funcs object in the listed source snapshot, creating a potential unresolved-symbol risk if referenced.
- The BIF1/PF1 register map differs from nearby NBIO 7.x files; selecting the wrong table would write wrong PF registers.
- `nbio_v7_11_ih_doorbell_range` uses direct SOC15 access while several related doorbell callbacks use PCIe-port access, so register access routing must match the hardware.
- Clock-gating callbacks return early when the support flag is absent, including disable requests, leaving previously enabled bits untouched if flags change.

## Test/Build Signals

- Build should verify the declared header symbols match implementation definitions, especially any RAS declaration.
- Doorbell tests should cover CSDMA, VPE0/VPE1, VCN0/VCN1, and IH ranges.
- Clock-gating tests should validate BIF256/USB4 CPM and TX power registers.
- IP-version tests should verify strap clearing for 7.11.0 through 7.11.4 and no action for others.
