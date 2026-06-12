# Research: sources/linux/drivers/net/dsa/sja1105/sja1105_clocking.c

## Purpose
This file programs SJA1105/SJA1110 clock generation and pad configuration for MII, RMII, RGMII, SGMII, RGMII delay lines, and SJA1110 microcontroller clock gating. It converts the static XMII configuration into packed CGU/AGU register writes over SPI.

## Important APIs/Data Structures
Local packed command structures include `sja1105_cfg_pad_mii`, `sja1105_cfg_pad_mii_id`, `sja1105_cgu_idiv`, `sja1105_cgu_pll_ctrl`, `sja1110_cgu_outclk`, and `sja1105_cgu_mii_ctrl`. Public functions include `sja1105pqrs_setup_rgmii_delay()`, `sja1110_setup_rgmii_delay()`, `sja1105_clocking_setup_port()`, `sja1105_clocking_setup()`, and `sja1110_disable_microcontroller()`.

## Control Flow
Clocking setup reads XMII mode and MAC/PHY role from the static config. Per port, `sja1105_clocking_setup_port()` dispatches to MII, RMII, RGMII, or no-op SGMII setup. MII setup controls IDIV and MII TX/RX/ext clocks according to MAC or PHY role. RMII setup optionally programs PLL1 for 50 MHz, disables IDIV, and routes reference/extended TX clocks. RGMII setup derives speed from MAC config, selects IDIV or PLL0, configures TX clock and pads, and invokes the chip-specific RGMII delay callback. After mode-specific setup, RX pad pull-down configuration is applied.

## Dependencies
The file depends on `sja1105.h`, static config entries for XMII and MAC config, chip-specific register maps in `sja1105_info::regs`, `sja1105_packing()`, `sja1105_xfer_buf()`, Linux packing operation enums, and phylink speed/interface concepts represented in SJA1105-specific enums.

## Integration Points
Main SJA1105 setup calls `sja1105_clocking_setup()` or variant-specific callbacks through `sja1105_info::clocking_setup`. Phylink reconfiguration can call per-port clocking setup when speed changes. Chip-info callbacks select `sja1105pqrs_setup_rgmii_delay()` or `sja1110_setup_rgmii_delay()` depending on hardware. SJA1110 setup can call `sja1110_disable_microcontroller()` to gate the watchdog/base microcontroller clocks.

## Risks
Clock-source arrays are indexed by port and assume valid port numbers within SJA1105 limits. Reserved register addresses are treated as no-ops, so missing register maps can silently skip intended programming. RGMII delay programming differs between SJA1105 P/Q/R/S and SJA1110, including inverted bypass semantics on SJA1110. Speed `AUTO` skips CGU programming, which is correct before link but can leave old clock settings if not revisited. Incorrect pad or PLL settings can prevent link even when DSA and phylink state looks correct.

## Test/Build Signals
Build signals include successful linkage with packing and SPI helpers. Runtime validation should exercise MII MAC/PHY roles, RMII MAC mode with PLL1, RGMII at 10/100/1000 speeds, RGMII internal delay properties at min/max values, SGMII no-op behavior, and SJA1110 microcontroller disable. SPI write failures should propagate as setup errors with port-specific logs.
