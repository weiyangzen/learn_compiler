# Research: sources/linux/drivers/gpu/drm/mediatek/mtk_hdmi_regs.h

## Purpose
Defines first-generation MediaTek HDMI register offsets, bit masks, audio/control fields, video config fields, system config fields, and the secure monitor call ID used by `mtk_hdmi.c`.

## Important APIs/Data Structures
This header is macro-only. It covers GRL interrupt/control registers, infoframe FIFO registers, I2S channel status and swap registers, N/CTS registers, audio format and packet controls, video source selection, ABIST registers, and HDMI system configuration bits such as `HDMI_ON`, `ANLG_ON`, `HDMI_RST`, `HDMI2P0_EN`, and `HDMI_PCLK_FREE_RUN`.

## Control Flow
There is no executable control flow. The macros are consumed by regmap read/modify/write operations in the HDMI v1 implementation.

## Dependencies
The definitions depend on common Linux bit macros such as `BIT()` and use plain constant expressions. No other file content is required for this header to describe register layout.

## Integration Points
`mtk_hdmi.c` uses these macros for protected system register access, video mute/black generation, infoframe transmission, audio packet control, channel status programming, PLL/deep-color setup, and DVI/HDMI mode selection.

## Risks
Several fields are single-byte or packed bit definitions, so incorrect masks can corrupt unrelated hardware controls. Register names are hardware-family-specific and should not be reused for HDMI v2. Duplicate macro definitions such as `GRL_INT_MASK` are present but expand to the same value.

## Test/Build Signals
Build signal is successful compilation of `mtk_hdmi.c` against these macros. Runtime validation comes indirectly from working HPD, video mode set, infoframes, and audio on v1 HDMI hardware.
