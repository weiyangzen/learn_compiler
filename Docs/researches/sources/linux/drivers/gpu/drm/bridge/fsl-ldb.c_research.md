# Research: sources/linux/drivers/gpu/drm/bridge/fsl-ldb.c

## Purpose

This file implements a Freescale/NXP LVDS Display Bridge for i.MX6SX, i.MX8MP, and i.MX93 style LDB blocks. It bridges RGB input to one or two LVDS channels, programs syscon control registers, manages the LDB clock, and attaches to a panel bridge.

## Important APIs/Data Structures

- `enum fsl_ldb_devtype` and `struct fsl_ldb_devdata` describe SoC-specific register offsets and control-register quirks.
- `struct fsl_ldb` stores device, DRM bridge, panel bridge, LDB clock, syscon regmap, SoC data, channel enable state, and termination-resistor option.
- `fsl_ldb_link_frequency()` computes LVDS clock rate as pixel clock times 7000 for single-link or 3500 for dual-link.
- `funcs` provides attach, atomic enable/disable, atomic state helpers, input bus format, and mode validation.

## Control Flow

- Probe allocates the bridge, reads SoC match data, gets the `ldb` clock and parent syscon regmap, discovers remote nodes on ports 1 and 2, determines channel enablement, finds the panel, handles optional termination resistor, creates a panel bridge, validates dual-link pixel order, stores driver data, and adds the bridge.
- Attach links this bridge to the panel bridge.
- Atomic enable reads the negotiated output LVDS bus format, finds the adjusted CRTC mode, sets the LDB clock rate, enables the clock, builds and writes `LDB_CTRL`, then for newer blocks programs `LVDS_CTRL`, waits for bandgap stabilization, and enables LVDS channels.
- Atomic disable disables LVDS channel state, clears LDB control, and disables the clock.
- Mode validation limits single-link modes to 80 MHz and dual-link modes to 160 MHz.

## Dependencies

- DRM bridge, panel bridge, OF graph, LVDS dual-link helpers, atomic helpers, and media bus formats.
- Linux clocks, syscon regmap, platform devices, and module infrastructure.
- Device tree graph ports for channel-to-panel routing.

## Integration Points

- Compatible strings are `fsl,imx6sx-ldb`, `fsl,imx8mp-ldb`, and `fsl,imx93-ldb`.
- Ports 1 and 2 indicate channel 0 and channel 1 outputs; both present means dual-link mode.
- The downstream endpoint is converted into a DRM panel bridge.
- The optional `nxp,enable-termination-resistor` property controls LVDS high-speed termination programming.

## Risks

- Dual-link supports only odd-even pixel order; even-odd pixel swap is rejected.
- If downstream bridges fail to negotiate LVDS formats, the driver falls back to SPWG24 and logs a warning.
- Clock rate mismatch is only warned about; the display may still be programmed with an inaccurate LVDS clock.
- SoC-specific `LVDS_CTRL_LVDS_EN` polarity is unusual on i.MX93 and must not be generalized accidentally.
- Channel detection depends on remote graph nodes, not on explicit channel enable properties.

## Test/Build Signals

- Build coverage requires the relevant DRM bridge and panel helper infrastructure.
- Probe should identify single-channel or dual-link mode and find a panel bridge.
- Atomic modesets should verify LVDS format bits, VSYNC polarity, clock rate, and channel enable bits.
- Mode validation tests should include clocks above and below single/dual-link limits.
