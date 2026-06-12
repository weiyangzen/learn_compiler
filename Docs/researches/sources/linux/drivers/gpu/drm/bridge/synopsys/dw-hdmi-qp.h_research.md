# Research: sources/linux/drivers/gpu/drm/bridge/synopsys/dw-hdmi-qp.h

## Purpose
`dw-hdmi-qp.h` is the private register-definition header for the Synopsys DesignWare HDMI QP transmitter library. It names main-unit, reset, clock, I2C, SCDC, video, audio, packet scheduler, packet contents, CEC, eARC, and interrupt registers and bitfields consumed by `dw-hdmi-qp.c`.

## Important APIs/Data Structures
- Main-unit and reset definitions such as `CORE_ID`, `CONFIG_REG`, `GLOBAL_SWRESET_REQUEST`, and `GLOBAL_SWDISABLE`.
- Clock-management fields such as `CMU_CONFIG*`, `CMU_STATUS`, and clock-off/lock bits.
- I2C/DDC fields such as `I2CM_INTERFACE_CONTROL*`, `I2CM_ADDR`, `I2CM_WR_MASK`, `I2CM_EXT_READ`, and segment-pointer masks.
- Audio fields such as `AUDIO_INTERFACE_CONFIG0`, `AUD_IF_I2S`, `I2S_LINES_EN()`, `AUD_FORMAT_MSK`, and `AUDIO_FIFO_CLR_P`.
- Packet scheduler and packet-content registers for AVI/VSI/HDR/SPD/audio infoframes.
- CEC TX/RX/control/status definitions and main interrupt status/mask/clear bits.
- eARC RX register ranges and interrupt definitions, even though the listed C implementation primarily uses HDMI TX/DDC/audio/CEC pieces.

## Control Flow
There is no executable control flow in the header. The constants are used by register reads, writes, and `regmap_update_bits()` calls in the QP transmitter implementation.

## Dependencies
The header includes `<linux/bits.h>` for `BIT()` and `GENMASK()` macros. It assumes consumers include appropriate integer and regmap definitions elsewhere.

## Integration Points
`dw-hdmi-qp.c` includes this header to program hardware. Platform PHY code may also need these definitions indirectly when coordinating with QP initialization. The register names reflect hardware block boundaries, making the file the main integration contract between the driver and HDMI QP register map.

## Risks
Incorrect bit masks or offsets directly corrupt hardware programming, especially for packet scheduling, I2C transfers, audio format selection, and CEC interrupts. The header is broad and includes many blocks not fully exercised by the current C file, so unused definitions may drift from hardware documentation unnoticed. Macros that encode shifts, masks, and enable bits must stay synchronized with the QP IP revision supported by platform drivers.

## Test/Build Signals
Build signals are compile-time resolution of all register macros used by `dw-hdmi-qp.c`. Runtime validation is indirect: successful EDID reads, infoframe transmission, audio playback, and CEC traffic indicate that the corresponding register definitions are usable on the target hardware.
