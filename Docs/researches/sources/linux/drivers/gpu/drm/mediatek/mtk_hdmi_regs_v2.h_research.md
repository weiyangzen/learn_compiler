# Research: sources/linux/drivers/gpu/drm/mediatek/mtk_hdmi_regs_v2.h

## Purpose
Defines register offsets, masks, and command enums for MediaTek HDMI v2 top, audio, infoframe, DDC, HDCP, HPD, video mute, downsampling, and TX configuration blocks.

## Important APIs/Data Structures
The header is mostly macro definitions plus `enum mtk_hdmi_ddc_v2_cmds`. Key groups include `TOP_CFG00/TOP_CFG01`, `TOP_INFO_EN/TOP_INFO_RPT`, AVI/audio/SPD/VSIF packet registers, `AIP_*` audio registers, `HPD_DDC_*` status/control fields, `DDC_CTRL` command fields, `SI2C_CTRL` FIFO access, and SoC-specific `HDMITX_CONFIG_MT8188`/`MT8195`.

## Control Flow
No executable flow is present. The DDC enum documents command values used by the v2 DDC driver, while the macros are used by regmap operations in HDMI v2 and DDC v2 code.

## Dependencies
Uses Linux `BIT()` and `GENMASK()` macro conventions. Field packing/unpacking is performed by call sites with `FIELD_PREP()` and `FIELD_GET()`.

## Integration Points
`mtk_hdmi_v2.c` uses the top/audio/video/IRQ/TX macros for bridge, audio, debugfs ABIST, HPD, and scrambling flows. `mtk_hdmi_ddc_v2.c` uses the DDC/SI2C/SCDC/HDCP polling macros.

## Risks
The guard macro name overlaps the v1 header guard name text, so both headers must not be included together in the same compilation unit. SoC-specific TX config offsets are selected through match data and must match compatible strings.

## Test/Build Signals
Build success of HDMI v2 and DDC v2 drivers verifies macro availability. Runtime validation is indirect: HPD interrupts, EDID/SCDC I2C, infoframe writes, audio startup, YUV420 downsampling, and ABIST debugfs depend on these definitions.
