# Research: sources/linux/drivers/video/fbdev/omap2/omapfb/dss/hdmi.h

## Purpose
This header defines the shared HDMI data model, register offsets, enums, inline register helpers, and cross-file function prototypes used by OMAP HDMI wrapper, PLL, PHY, core, common, and audio code.

## Important APIs/Data Structures
Register constants cover HDMI wrapper, wrapper IRQ flags, PLL control, and PHY registers. Enums describe PLL and PHY power commands, HDMI vs DVI mode, video packing, audio channel/type/justification/sample ordering/sample size/transfer mode/layout/CTS/MCLK settings.

Data structures include `hdmi_video_format`, `hdmi_config`, `hdmi_audio_format`, `hdmi_audio_dma`, `hdmi_core_audio_i2s_config`, `hdmi_core_audio_config`, `hdmi_wp_data`, `hdmi_pll_data`, `hdmi_phy_data`, `hdmi_core_data`, and the top-level `struct omap_hdmi`. Inline helpers include `hdmi_write_reg()`, `hdmi_read_reg()`, `REG_FLD_MOD`, `REG_GET`, `hdmi_wait_for_bit_change()`, and `hdmi_mode_has_audio()`.

## Control Flow
The header itself does not run control flow, but it defines the objects passed through the HDMI pipeline. `struct omap_hdmi` aggregates wrapper, PLL, PHY, core, current config, regulator, output device, audio child platform device, audio state, and locking. Implementation files initialize these sub-blocks, compute and program PLL/PHY/video/audio state, and use the inline register helpers for low-level access.

## Dependencies
The header depends on Linux delay, IO, platform device, HDMI infoframe, omapfb DSS, and OMAP HDMI audio headers. It includes `dss.h` for `struct dss_pll`, PLL ids/clock info, and bitfield helpers.

## Integration Points
`hdmi4.c` uses the top-level `struct omap_hdmi` and the wrapper/PLL/PHY/core/audio prototypes to bind the HDMI output. Other HDMI implementation files provide the functions declared here, including wrapper video/audio control, PLL compute/init/uninit, PHY configuration/lane parsing, OF lane parsing, ACR computation, and audio register programming.

## Risks
This header is a tight ABI between several private HDMI implementation files; changing struct fields or enum values can break wrapper/core/PHY/audio agreement. Register helpers use raw MMIO access and assume valid mapped bases and bit ranges. `hdmi_wait_for_bit_change()` returns the observed field value on timeout rather than a negative errno, so callers must compare carefully. Audio state in `struct omap_hdmi` uses both mutex and spinlock discipline that implementation files must respect.

## Test and Build Signals
Build HDMI4/HDMI5, wrapper, PHY, PLL, core, and audio users together. Validate register offsets and bit definitions against hardware-specific implementation expectations, check HDMI/DVI audio gating, verify lane parsing data flows into `hdmi_phy_data`, and exercise audio platform registration plus start/stop/config paths.
