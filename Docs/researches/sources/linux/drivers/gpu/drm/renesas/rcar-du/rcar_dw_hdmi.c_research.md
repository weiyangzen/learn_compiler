# Research: sources/linux/drivers/gpu/drm/renesas/rcar-du/rcar_dw_hdmi.c

## Purpose
This is the Renesas R-Car Gen3 platform wrapper for the Synopsys DesignWare HDMI bridge. It supplies mode validation and HDMI PHY I2C programming parameters to the generic `dw_hdmi` driver.

## Important APIs and Data Structures
`struct rcar_hdmi_phy_params` maps pixel-clock thresholds to three PHY register values: operation/PLL divider, current/GMP control, and divider control. `rcar_dw_hdmi_plat_data` passes `output_port`, `mode_valid`, and `configure_phy` callbacks to `dw_hdmi_probe()`.

## Control Flow
Probe calls `dw_hdmi_probe()` with platform data and stores the returned handle as platform driver data. Remove calls `dw_hdmi_remove()`. Mode validation rejects clocks above 297 MHz. PHY configuration walks the threshold table, selects the first entry whose maximum pixel clock is at least the requested clock, and writes three PHY registers through `dw_hdmi_phy_i2c_write()`.

## Dependencies
It depends on the DRM bridge `dw_hdmi` library, DRM modes, Linux platform driver APIs, and OF matching. It matches `renesas,rcar-gen3-hdmi`.

## Integration Points
Device tree instantiates this platform driver as the HDMI encoder/bridge in the DU output graph. Downstream mode setting is handled by the DesignWare HDMI core.

## Risks
The 297 MHz limit is tied directly to the PHY table; adding higher-rate support requires table and mode validation updates together. Incorrect table thresholds or register values would cause link instability without compiler-visible errors.

## Test and Build Signals
Build coverage comes from enabling the R-Car HDMI wrapper and DesignWare HDMI support. Runtime signals are bridge probe, successful modes at or below 297 MHz, rejection of higher-clock modes, and stable HDMI output after PHY programming.
