# Research: sources/linux/drivers/gpu/drm/bridge/analogix/analogix-anx78xx.h

## Purpose
This header defines ANX78xx-specific register offsets and bit fields for the receiver pages and the TX_P1 page. It complements the shared DPTX and TX common headers used by the ANX78xx SlimPort driver.

## Important APIs/Data Structures
- The header exposes only preprocessor constants, not C functions or structs.
- RX_P0 definitions cover HDMI/TMDS reset, system status, HDMI mute, power down, audio/video auto control, interrupt status/masks, TMDS control, video status/data range, audio channel status, chip control, and packet-received status.
- RX_P1 definitions cover HDCP shadow/status and InfoFrame packet fields.
- TX_P1 definitions cover link-training tuning registers, audio interface controls, training-pattern memory, and firmware version.
- It includes `analogix-i2c-dptx.h` and `analogix-i2c-txcommon.h`, making the driver-visible register map span TX_P0, TX_P1, TX_P2, RX_P0, and RX_P1.

## Control Flow
The header has no runtime control flow. It shapes control flow in `analogix-anx78xx.c` by naming the registers used during RX initialization, TX initialization, interrupt handling, HPD output control, TMDS status checks, and InfoFrame programming.

## Dependencies
- Requires kernel `BIT()` definitions through included contexts.
- Depends on the local shared Analogix I2C DisplayPort transmitter register headers.

## Integration Points
- Included directly by `analogix-anx78xx.c`.
- Constants such as `SP_SYSTEM_STATUS_REG`, `SP_TMDS_CLOCK_DET`, and `SP_TMDS_DE_DET` drive HDMI-input detection before link training.
- `SP_HDMI_MUTE_CTRL_REG`, `SP_AUD_MUTE`, and `SP_VID_MUTE` are used during RX setup and link training.
- InfoFrame constants are used to send AVI metadata through the transmitter.

## Risks
- Incorrect bit definitions can silently program the wrong I2C page or register field.
- Some comments document undocumented or reserved bits, so future hardware revisions may not behave identically.
- Because this is a macro-only interface, the compiler cannot type-check register page usage.

## Test/Build Signals
- Compile failures surface missing constants or include-order issues.
- Functional validation requires the ANX78xx driver to initialize HDMI RX, react to HDMI status interrupts, and complete DP link training.
