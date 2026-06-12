# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_0_3_offset.h

## Purpose

This generated AMDGPU register header publishes the MMIO register offsets for the DPCS 3.0.3 block. It covers two DisplayPort PCS transmit instances, `DPCSTX0`/`RDPCSTX0` and `DPCSTX1`/`RDPCSTX1`, plus the corresponding `DPCSSYS_CR0` and `DPCSSYS_CR1` configuration-register windows.

The file is data-only: it has an SPDX/license header, an include guard, address-block comments, and `#define` constants. It does not contain executable C code.

## Important APIs/Data Structures

- `mmDPCSTX0_*` and `mmDPCSTX1_*` macros define the legacy DPCS transmitter control registers for symbol clock control, TX control, CBUS control, interrupt control, and PLL update address/data.
- `mmRDPCSTX0_*` and `mmRDPCSTX1_*` macros define the retimer/remote DPCS transmitter register space, including top-level control, clock control, interrupt control, PLL update data, CR address/data, SRAM control, scratch/spare registers, PHY controls 0 through 14, fuse registers, RX load values, DMCU DPALT controls, and DPALT access control.
- `mmDPCSSYS_CR0_DPCSSYS_CR_ADDR`, `mmDPCSSYS_CR0_DPCSSYS_CR_DATA`, `mmDPCSSYS_CR1_DPCSSYS_CR_ADDR`, and `mmDPCSSYS_CR1_DPCSSYS_CR_DATA` alias the CR address/data windows for the two instances.
- Every offset macro has a companion `_BASE_IDX` macro. In this file all `_BASE_IDX` values are `2`, which lets AMD register access helpers select the correct MMIO aperture/base table entry.

## Control Flow

There is no runtime control flow in this header. Its logical flow is the hardware layout:

1. `DPCSTX0` register offsets start at `0x2928`.
2. `RDPCSTX0` register offsets start at `0x2930`.
3. `DPCSSYS_CR0` aliases CR address/data at `0x2934` and `0x2935`.
4. `DPCSTX1` register offsets start at `0x2a00`.
5. `RDPCSTX1` register offsets start at `0x2a08`.
6. `DPCSSYS_CR1` aliases CR address/data at `0x2a0c` and `0x2a0d`.

The two instances use the same internal ordering with a `0xd8` offset delta between corresponding instance-0 and instance-1 addresses, for example `mmDPCSTX0_DPCSTX_TX_CLOCK_CNTL` at `0x2928` and `mmDPCSTX1_DPCSTX_TX_CLOCK_CNTL` at `0x2a00`.

## Dependencies

This file depends only on the C preprocessor. Consumers are expected to include it alongside the matching field definition header, `dpcs_3_0_3_sh_mask.h`, so code can combine a register address macro with the correct field mask and shift macros.

The register names imply use by AMD display and link/PHY code in the DRM driver, but this header itself does not include those consumers or define helper functions.

## Integration Points

- AMDGPU register access macros normally consume `mm...` symbols and `_BASE_IDX` values to read or write hardware registers.
- The matching `dpcs_3_0_3_sh_mask.h` file provides bitfield names for these offsets. For example, software writes `mmRDPCSTX0_RDPCSTX_CLOCK_CNTL` using `RDPCSTX0_RDPCSTX_CLOCK_CNTL__..._MASK` fields.
- The `DPCSSYS_CR*` aliases overlap the `RDPCS_TX_CR_ADDR` and `RDPCS_TX_CR_DATA` offsets, so CR-window access code can use either the system-level name or the RDPCS name depending on the abstraction layer.
- The PHY control and fuse offsets are integration points for link training, PHY power sequencing, PLL programming, lane enablement, and DPALT ownership handoff.

## Risks

- The header is generated hardware data. A wrong address or `_BASE_IDX` value would compile cleanly but could read or write the wrong hardware register.
- Several system CR macros intentionally alias RDPCS CR address/data offsets. A maintainer could mistake this for duplication unless they understand the shared hardware window.
- Instance-specific names are fully duplicated. Copy/paste mistakes in driver code can silently program instance 0 while intending instance 1, or vice versa.
- The offset header has no `mmDPCSTX0_DPCSTX_DEBUG_CONFIG` entry, while the matching shift/mask header defines a `DPCSTX0_DPCSTX_DEBUG_CONFIG` field. Consumers should not assume every field section has a visible offset in this file.
- These registers manipulate clocks, soft resets, FIFOs, PLLs, and PHY power states. Incorrect sequencing can cause display link failures or hangs even though the constants themselves are syntactically valid.

## Test/Build Signals

- A C build that includes this header validates include-guard syntax and macro spelling at compile time only for the macros referenced by compiled code.
- There are no direct unit tests inside the header. Practical validation comes from AMDGPU display bring-up, link training, hotplug/display mode tests, and any compile coverage of code that references the `mm...` symbols.
- Static checks can compare this file against `dpcs_3_0_3_sh_mask.h` for expected register-name pairing and against AMD register-generation sources, but the file itself has no self-checking mechanism.
