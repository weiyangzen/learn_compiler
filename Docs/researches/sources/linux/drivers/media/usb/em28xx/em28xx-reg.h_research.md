# Research: sources/linux/drivers/media/usb/em28xx/em28xx-reg.h

## Purpose

This header centralizes em28xx-family register addresses, bit masks, endpoint constants, default control values, transport-stream flags, IR protocol encodings, audio-source values, and bridge chip IDs used by the em28xx driver extensions.

## Important APIs/Data Structures

- GPIO/GPO bit macros `EM_GPIO_0` through `EM_GPIO_7` and `EM_GPO_0` through `EM_GPO_3` describe bridge output masks.
- Register macros cover chip configuration, I2C clocking, USB suspend, audio source, XCLK, video input mode/control, image controls, capture geometry, scaler, VBI, AC97, IR, EM2874 transport stream, and EM202 codec/vendor registers.
- Output-format macros such as `EM28XX_OUTFMT_YUV422_Y0UY1V` and `EM28XX_OUTFMT_RGB_16_656` are consumed by V4L2 format setup.
- IR macros define internal register locations and EM2874 protocol configuration values.
- `enum em28xx_chip_id` maps numeric chip IDs to bridge variants including EM2800, EM2860, EM2874, EM28174, EM28178, and EM2828X.

## Control Flow

There is no runtime control flow in this header. Code paths in the I2C, input, VBI, DVB, video, audio, and core files include these constants and use them when programming bridge registers or decoding detected chip IDs.

## Dependencies

- The macros use `BIT()` and fixed-width integer assumptions supplied by Linux headers included before or through `em28xx.h`.
- `em28xx.h` includes this header and exposes the constants to all em28xx extension modules.

## Integration Points

- `em28xx-video.c` uses video mode, VBI, scaler, output-format, and image-control register constants.
- `em28xx-i2c.c` uses I2C clock constants and secondary-bus selection.
- `em28xx-input.c` uses IR and XCLK protocol bits plus USB suspend snapshot status.
- `em28xx-dvb.c` and board setup code use transport-stream and GPIO definitions for digital capture enablement.
- Audio code outside this work item uses AC97, audio source, and EM202 constants declared here.

## Risks

- Register constants are hardware ABI: a wrong address or bit mask can silently break capture, audio, I2C, IR, or TS transport on real devices.
- Several registers have variant-specific meanings, especially EM25xx/EM276x camera registers and EM2874 GPIO/TS registers.
- The `enum em28xx_chip_id` list is noted as incomplete; missing IDs may force fallback behavior elsewhere.
- Some bit names encode observed behavior rather than fully documented hardware semantics, so cleanup edits can remove important device-specific quirks.

## Test/Build Signals

- Build failures appear quickly if renamed constants are not updated across em28xx modules.
- Runtime validation is hardware-specific: correct I2C bus selection, XCLK protocol changes, VBI geometry, image controls, and transport-stream enable flags are practical signals.
- Debug register access through V4L2 advanced debug paths can confirm that expected register addresses and lengths are used.
