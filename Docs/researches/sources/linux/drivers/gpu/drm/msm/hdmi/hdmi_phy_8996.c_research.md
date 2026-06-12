# Research: sources/linux/drivers/gpu/drm/msm/hdmi/hdmi_phy_8996.c

## Purpose
Implements the HDMI PHY/PLL clock provider for Qualcomm 8996-generation HDMI hardware. It calculates QSERDES PLL parameters from requested pixel clock rates, programs common and TX-lane registers, and exposes the PLL through the common clock framework.

## Important APIs and Data Structures
`struct hdmi_pll_8996` stores the platform device, `clk_hw`, QSERDES common MMIO, and four TX-lane MMIO bases. `struct hdmi_8996_phy_pll_reg_cfg` is the computed register image for common PLL and per-lane TX controls. `struct hdmi_8996_post_divider` captures selected VCO, ratio, band, and HS clock divider. Public integration is through `msm_hdmi_pll_8996_init()` and `const struct hdmi_phy_cfg msm_hdmi_phy_8996_cfg`.

## Control Flow
Clock `set_rate` calls `pll_calculate()`, which derives bit clock, TMDS clock, post-divider/VCO selection, fractional divider fields, loop control values, lock compare values, and per-lane drive/emphasis settings. It then powers down the PHY, writes QSERDES common setup, per-lane configuration, mode bits, and barriers before enabling. `prepare` toggles PHY config, polls PLL lock, enables TX transceivers, disables SSC, waits for PHY ready, and restarts retiming. `unprepare` writes a shutdown config. Init maps the PLL and four TX lane resources, registers `hdmipll`, and publishes it as an OF clock provider.

## Dependencies
Depends on the Linux CCF (`clk_hw`, `clk_ops`, `devm_clk_hw_register()`), platform MMIO resources named `hdmi_pll` and `hdmi_tx_l0` through `hdmi_tx_l3`, `hdmi.h` register definitions, delay helpers, and `platform_get_drvdata()` returning the common `struct hdmi_phy`.

## Integration Points
Selected from `hdmi_phy.c` for `MSM_HDMI_PHY_8996`. The HDMI controller uses the registered `hdmipll` clock to set display pixel rates, while common PHY resource management supplies `vddio`, `vcca`, `iface`, and `ref`.

## Risks
PLL math is sensitive to integer division and thresholds at 750 MHz, 1.5 GHz, and 3.4 GHz bit clock. `pll_get_post_div()` retries in half-rate mode only once and returns `-EINVAL` if no VCO is valid. Lock/ready polling returns boolean success rather than detailed errors. Register sequences are hardware-specific; missing MMIO resource names or wrong lane indexing prevents probe. `recalc_rate()` reconstructs rate from lock compare registers, so it may not exactly match requested pixel clock.

## Test and Build Signals
Build requires 8996 QSERDES register definitions and CCF. Runtime signals include successful `hdmipll` registration, accepted rates within 25-600 MHz, PLL lock status, PHY ready status, and HDMI signal integrity at low/mid/high TMDS rates. Exercise mode changes across thresholds and failure paths for absent MMIO resources.
