# Research: sources/linux/drivers/gpu/drm/renesas/rcar-du/rcar_lvds.c

## Purpose
This file implements the R-Car LVDS DRM bridge. It programs LVDS channel routing, LVDS modes, simple and extended PLLs, dual-link stripe operation, runtime power, and bridge chaining to panels or downstream bridges.

## Important APIs and Data Structures
Exported APIs are `rcar_lvds_pclk_enable()`, `rcar_lvds_pclk_disable()`, `rcar_lvds_dual_link()`, and `rcar_lvds_is_connected()`. Key internal structures are `struct rcar_lvds`, `struct rcar_lvds_device_info`, `enum rcar_lvds_mode`, and `enum rcar_lvds_link_type`. Quirk flags encode lane inversion, Gen3 LVEN ordering, PWD presence, extended PLL support, and dual-link support.

## Control Flow
Probe allocates a DRM bridge, parses panel/bridge and companion DT links, maps registers, gets clocks and reset, enables runtime PM, and registers the bridge. Atomic enable resumes the device, optionally enables a companion bridge, configures control routing and lane order, programs stripe mode, sets PLLs, selects LVDS mode from sink bus format, sequences LVEN/PWD/PLL/LVRES bits, and waits for PLL startup where needed. Disable reverses the hardware sequence and handles companion shutdown. D3/E3 extended PLL users can explicitly enable or disable a pixel clock independent of LVDS output.

## Dependencies
It depends on DRM bridge, panel, and OF graph helpers; clock, reset, runtime PM, MMIO, and SoC revision matching; and local LVDS register definitions.

## Integration Points
The DU output graph attaches this bridge to panels or bridges. DU code can use the exported pixel-clock helpers when the LVDS block supplies a dot clock even without a connected LVDS sink.

## Risks
The extended PLL calculation chooses the closest clock across optional inputs; missing clocks or bad DT can block probe. Dual-link operation mutates companion private state, explicitly noted as a FIXME. Enable and disable bit ordering is hardware-sensitive, especially D3/E3 where early LVDS disable can stall DU vblank waits.

## Test and Build Signals
Signals include bridge probe for supported compatible strings, correct single-link and dual-link DT detection, valid clock output on D3/E3, mode clock clamping to 148.5 MHz, and stable enable/disable across runtime PM and suspend/resume.
