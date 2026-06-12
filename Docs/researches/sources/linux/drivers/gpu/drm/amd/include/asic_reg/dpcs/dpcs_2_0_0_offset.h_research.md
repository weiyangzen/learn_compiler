# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_0_0_offset.h

## Purpose

This header defines DPCS 2.0.0 display register offsets for DisplayPort transmitter, retimer/PHY-facing transmitter, CR access, receiver, and related DPCSSYS blocks. It is a generated offset map used by AMDGPU display code to address repeated DPCS instances.

## Important APIs/Data Structures

- `_dpcs_2_0_0_OFFSET_HEADER` is the include guard.
- `mmDPCSTX0` through `mmDPCSTX5` groups define per-link TX clock, TX control, CBUS, interrupt, PLL update, and debug registers.
- `mmRDPCSTX0` through `mmRDPCSTX5` groups define per-link retimer/PHY-side controls: clock, interrupt, PLL update, CR address/data, SRAM, memory power, scratch, debug, `PHY_CNTL0..14`, `PHY_FUSE0..3`, RX load value, DMCU DPALT controls, and DPALT control.
- `mmDPCSSYS_CR0` through `mmDPCSSYS_CR5` alias each link's CR address/data pair.
- `mmDPCSRX_*` defines shared receiver-side PHY, clock, RX, CBUS, error status, index-mode, and debug registers.
- Every exported offset has a matching `_BASE_IDX`, and all visible base indices in this file are `2`.

## Control Flow

There is no executable control flow. The file is an address table grouped by generated `addressBlock` comments and link base-address comments. Runtime behavior is supplied by display register-access helpers that consume these constants.

## Dependencies

The file has no `#include` directives. It is normally paired with a DPCS 2.0.0 sh/mask header for field definitions, although this work item only includes the offset header. Correct use also depends on AMDGPU display code selecting the DPCS 2.0.0 register map for the active ASIC/IP version.

## Integration Points

The offsets integrate with DisplayPort link bring-up, PLL programming, PHY configuration, retimer control, DPALT/DMCU interactions, CR bus access, receiver status handling, and DPCS debug paths. The repeated TX/RDPCSTX layout across six links lets display code select a link-specific macro family or derive tables from the generated names.

## Risks

- The header covers many repeated blocks with similar names; using a TX3 macro on a TX4 path would compile but access the wrong link.
- CR aliases such as `mmDPCSSYS_CRn_DPCSSYS_CR_ADDR` share the same underlying offsets as each link's `RDPCS_TX_CR_ADDR`, so callers must understand the aliasing.
- Only offsets are present. Without matching masks, field writes require another metadata source or careful external definitions.
- All base indices are `2`; code copied from other ASIC register maps with a different base index would misaddress registers.
- Some address ranges are sparse, with gaps between logical groups, so callers should not assume every numeric offset in a range is valid.

## Test/Build Signals

Build validation confirms the display code can resolve the DPCS 2.0.0 register names. Stronger signals are DisplayPort link training success across all available links, correct PLL update sequencing, PHY register readback through CR address/data paths, receiver error-status reads, and no invalid-register access reports when exercising debug and DPALT controls.
