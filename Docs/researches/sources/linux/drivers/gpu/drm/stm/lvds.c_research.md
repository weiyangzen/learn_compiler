# Research: sources/linux/drivers/gpu/drm/stm/lvds.c

## Purpose
`lvds.c` implements the STM32MP25 LVDS DRM bridge. It configures LVDS host data mapping, single/dual-link routing, PHY PLLs, a provided pixel clock, panel or downstream bridge attachment, and atomic enable/disable sequencing.

## Important APIs/Data Structures
`struct stm_lvds` stores MMIO base, device, peripheral/reference clocks, the exported pixel clock `lvds_ck_px`, selected primary/secondary PHY info, DRM bridge/connector/panel objects, hardware version, and link type. `struct lvds_phy_info` and `struct phy_reg_offsets` describe per-PHY register layouts. `enum lvds_link_type` and `enum lvds_pixel` model link topology and lane bit mapping. Static JEIDA and VESA RGB888 bitmaps define LVDS lane serialization.

## Control Flow
Probe allocates a DRM bridge, finds a panel or next bridge on output port 1, maps registers, enables the peripheral clock, resets hardware, inspects OF graph ports 1 and 2 to determine single or dual link mode, gets the reference clock, registers the LVDS pixel clock provider, records hardware version, adds the DRM bridge, and disables the peripheral clock. Pixel-clock enable prepares pclk/ref clocks, releases PHY reset, configures PLL dividers, enables secondary then primary PHYs as needed, and waits for PLL lock. Bridge attach either chains to a next bridge or creates an LVDS connector for a panel. Atomic enable configures mode, data mapping, enables LVDS, and powers the panel; atomic disable reverses that.

## Dependencies
The file depends on DRM bridge, connector, panel, OF graph LVDS helpers, common clock provider APIs, reset controls, MMIO polling, platform devices, and media bus formats.

## Integration Points
The OF compatible is `"st,stm32mp25-lvds"`. The exported `clk_pix_lvds` clock is consumed by LTDC as an optional LVDS pixel clock. The DRM bridge attaches downstream of LTDC and upstream of a panel or another bridge.

## Risks
Only RGB888 JEIDA and VESA mappings are configured; RGB666 logs unsupported. PLL programming is integer-only and hardcodes test divider `TDIV`. Some error paths after enabling clocks or partial PHY setup do not fully unwind all enabled resources. Mode selection uses the first connector mode, which assumes fixed-panel ordering.

## Test/Build Signals
Build requires `CONFIG_DRM_STM_LVDS`. Runtime validation includes probe with valid OF ports, pixel clock provider registration, correct single/dual-link detection, PLL lock, panel mode enforcement, data mapping matching panel bus format, and clean enable/disable without clock leaks.
