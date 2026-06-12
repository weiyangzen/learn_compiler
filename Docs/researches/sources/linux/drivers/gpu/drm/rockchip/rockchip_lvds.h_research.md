# Research: sources/linux/drivers/gpu/drm/rockchip/rockchip_lvds.h

## Purpose
`rockchip_lvds.h` defines the RK3288 and PX30 LVDS register offsets, bitfields, and helper macros used by the LVDS component implementation. It is a hardware register map for LVDS/TTL lane enablement, PLL setup, GRF configuration, output format, channel selection, and PX30 LVDS P2S controls.

## Important APIs/Data Structures
- RK3288 register offsets cover channel control registers, PLL registers, TX enable/disable, channel-1 offset, and GRF SOC control registers.
- RK3288 bit definitions cover LVDS/TTL enablement, lane enables, lane bias/mode/data bits, PLL fbdiv/prediv encoding, VOP source selection, dual-channel selection, clock inversion, and power-down.
- LVDS format constants encode VESA/JEIDA and 18/24-bit modes.
- PX30 macros use `FIELD_PREP_WM16()` to create write-mask values for clock tie/invert, DCLK invert, format, mode enable, MSB selection, P2S enable, and VOP selection.

## Control Flow
The header has no executable control flow. Its macros are consumed by `rockchip_lvds.c` to build register values during power-on, power-off, GRF format selection, VOP source selection, and PX30 PHY/P2S configuration.

## Dependencies
- Includes Linux `BIT` and `hw_bitfield` helpers for bit definitions and write-mask field construction.
- Assumes GRF write-mask register semantics where upper bits select writable lower bits.
- Closely couples to RK3288 and PX30 LVDS hardware programming sequences in the implementation.

## Integration Points
- RK3288 power-on/off writes use the channel/lane/PLL/TX constants directly.
- RK3288 GRF configuration uses format, dual, TTL, channel, phase, and clock inversion constants.
- PX30 configuration uses write-mask macros with `regmap_update_bits()` to select format, VOP, and mode/P2S state.

## Risks
- Register constants are hardware-critical; incorrect masks can damage output timing or leave LVDS lanes powered incorrectly.
- VESA/JEIDA and 18/24-bit constants are parsed from panel `data-mapping`, so any mismatch with panel expectations produces color bit-order issues.
- GRF write-mask macros must be used with the correct register update pattern; using raw bit values would fail to update protected fields.

## Test/Build Signals
- Build validates macro availability and header inclusion through `rockchip_lvds.c`.
- Hardware validation should inspect GRF/LVDS register values for RK3288 RGB/LVDS/dual-LVDS and PX30 LVDS modes.
- Display tests should verify lane enablement, clock polarity, VESA/JEIDA mapping, and 18/24-bit panel color correctness.
