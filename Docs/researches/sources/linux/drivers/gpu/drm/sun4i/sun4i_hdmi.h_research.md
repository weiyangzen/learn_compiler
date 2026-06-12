# Research: sources/linux/drivers/gpu/drm/sun4i/sun4i_hdmi.h

## Purpose
`sun4i_hdmi.h` defines the shared register map, variant data, and main state structure for the legacy Allwinner HDMI controller and its helper files, including DDC clock support.

## Important APIs/Data Structures
The header declares HDMI control, IRQ, HPD, video timing, infoframe, pad, PLL, CEC, packet, DDC, and A31-specific DDC register offsets and bitfields. `struct sun4i_hdmi_variant` captures per-SoC differences: reset/parent-clock presence, pad/PLL init values, DDC clock field/divider parameters, TMDS divider offset, regmap fields for I2C/DDC control, FIFO behavior, and FIFO direction support. `struct sun4i_hdmi` embeds DRM connector/encoder objects and stores device, MMIO/regmap, reset, parent clocks, generated DDC/TMDS clocks, I2C adapters, and DDC regmap fields.

## Control Flow
Other HDMI source files use these definitions to initialize pads/PLL, program video timings, manage HPD/CEC/DDC, and create the DDC/TMDS clocks. `sun4i_hdmi_ddc_clk.c` specifically consumes `variant->ddc_clk_reg`, pre-divider, and M offset to register the DDC clock.

## Dependencies
The header depends on DRM connector/encoder types, Linux regmap, media CEC pin support, clocks, resets, and I2C concepts used by the full HDMI driver.

## Integration Points
This header is the central contract between HDMI encoder, I2C/DDC, TMDS clock, DDC clock, and variant-specific code. It also defines public packet type IDs for AVI infoframe handling.

## Risks
The many variant fields must be initialized consistently by SoC-specific HDMI code. DDC register fields differ between sun4i and sun6i layouts, so using the wrong variant data can break EDID reads. FIFO threshold inclusivity differs by hardware and is explicitly modeled to avoid off-by-one transfer bugs.

## Test/Build Signals
Build validation comes from all HDMI helper objects including this header. Runtime signals include HPD detection, successful EDID over DDC, stable TMDS clock setup, correct video timings, and optional CEC operation where enabled.
