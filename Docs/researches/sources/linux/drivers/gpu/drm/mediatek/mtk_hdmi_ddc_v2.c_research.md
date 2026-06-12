# Research: sources/linux/drivers/gpu/drm/mediatek/mtk_hdmi_ddc_v2.c

## Purpose
Implements the HDMI v2 DDC I2C adapter for EDID and SCDC transactions on newer MediaTek HDMI TX hardware.

## Important APIs/Data Structures
`struct mtk_hdmi_ddc` stores device, parent HDMI regmap, DDC clock, and adapter. Core helpers are `mtk_ddcm_write_hdmi()`, `mtk_ddcm_read_hdmi()`, `mtk_hdmi_fg_ddc_data_read()`, `mtk_hdmi_ddc_fg_data_write()`, and the I2C algorithm `mtk_hdmi_ddc_v2_algorithm`.

## Control Flow
Probe obtains the parent HDMI regmap, enables the DDC clock with devm, initializes runtime PM, and registers the adapter with devm. The transfer function tracks an offset written by DRM EDID or SCDC code, then uses that offset for following reads because the hardware embeds the offset into read commands. Reads clear FIFO, choose EDID or normal delay counts, split data into 16-byte chunks, poll for completion, read bytes through `SI2C_CTRL`, and confirm each byte. Writes fill the 16-byte transfer FIFO and issue a sequential write command.

## Dependencies
Uses regmap fields from `mtk_hdmi_regs_v2.h`, runtime PM, clocks, I2C core, DRM EDID address constants, and platform device support.

## Integration Points
Created as an HDMI subdevice populated by `mtk_hdmi_v2_probe()` and referenced by the HDMI connector's DDC phandle. It also supports SCDC address handling for HDMI 2.0 scrambling/high-TMDS control.

## Risks
Hardware FIFO size limits writes to 16 bytes. The offset tracking is local to one transfer call and assumes standard write-then-read message sequences. Bus-low and no-ACK recovery is limited to clocking SCL and aborting timed-out transfers.

## Test/Build Signals
Build requires v2 register definitions and I2C/regmap APIs. Runtime signals include adapter registration named `mediatek-hdmi-ddc-v2`, successful EDID reads, successful SCDC reads/writes, and no `DDC I2C` timeout warnings.
