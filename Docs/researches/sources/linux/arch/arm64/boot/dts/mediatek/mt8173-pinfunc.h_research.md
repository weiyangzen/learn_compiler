# Research: sources/linux/arch/arm64/boot/dts/mediatek/mt8173-pinfunc.h

## Purpose
This header defines devicetree pin multiplexing constants for the MT8173 SoC. It maps pins `0` through `134` to their legal mux functions and provides the symbolic bridge between board DTS pin configuration and the MediaTek pinctrl driver’s encoded pin-function representation.

## Important APIs/Data Structures
The file exports macros in the form:
- `MT8173_PIN_<n>_<pad>__FUNC_<signal>`
- Each macro expands to `(MTK_PIN_NO(<n>) | <mode>)`

The macro inventory shows several major pin groups:
- Audio and serial interfaces: `I2S*`, `PCM*`, `MRG_*`, `AUD_SPDIF`, UART pins.
- Display and imaging: `DSI*_TE`, `DISP_PWM1`, camera-related `CM*` signals.
- Storage and removable interfaces: `MSDC3_*`.
- HDMI sideband and control: `CEC`, `HDMISCK`, `HDMISD`, `HTPLG`.
- System control and misc: `IDDIG`, `WATCHDOG_AO`, `SRCLKENA0`, `CLKM*`.
- Debug and flash-related alternates: `DBG_MON_*`, serial flash signals, and `AP_MD32_JTAG_*`.

## Control Flow
Like the other pinfunc headers, this file is declarative rather than executable:
1. The header is included by MT8173 devicetree sources.
2. Pinctrl nodes select the appropriate `MT8173_PIN_*__FUNC_*` constants.
3. Those constants become DT properties in the compiled blob.
4. Platform pinctrl code interprets them and applies the mux state in hardware.

The file sequencing is informative. Early pins are heavily multiplexed general-purpose/EINT pads, the middle portion transitions through storage, HDMI, camera, and UART blocks, and the tail contains concentrated audio/data interface pins such as `I2S0_*` and a final `SDA4`/`SCL4` pair.

## Dependencies
The header directly depends on `<dt-bindings/pinctrl/mt65xx.h>` for `MTK_PIN_NO()`. It also assumes the standard MediaTek DT binding scheme where the mux mode value is ORed into the encoded pin identifier.

No functions or structs are declared locally; the file is purely a constant definition surface.

## Integration Points
This header integrates with:
- MT8173 board DTS/DTSI files.
- Kernel pinctrl configuration for display, audio, HDMI, camera, storage, and debug-capable boards.
- Subsystem-specific pin groups for USB VBUS drive, UART routing, external clocks, and camera module connections.

Its pin inventory shows MT8173’s role as a multimedia-oriented SoC: there is strong coverage for HDMI, display timing, camera sensor pins, and multiple audio transport options.

## Risks
- The same physical pin frequently offers unrelated functions such as audio, UART, flash, and debug, so board DTS mistakes can create conflicts that are difficult to diagnose.
- Several function names appear in alternate placements, for example multiple `USB_DRVVBUS` routes and overlapping `I2S` mappings, so a syntactically correct DTS can still be electrically wrong.
- Older naming conventions such as suffixed underscores in `SPI_CK_3_` or `DBG_MON_A_20_` reduce readability and hint at machine-generated origin, which makes manual review less reliable.
- Because this header encodes SoC wiring policy into macros, any silicon or package variant mismatch would surface as board integration failures rather than compiler errors.

## Test/Build Signals
Build signals are straightforward: successful preprocessing and DTB compilation for MT8173 targets indicates the macro surface is intact.

Useful runtime validation points are:
- HDMI behavior on `CEC`, `HTPLG`, `HDMISCK`, and `HDMISD`.
- Audio routing across `I2S*`, `PCM*`, and `MRG_*`.
- Storage bring-up on `MSDC3_*`.
- USB role/power behavior on `IDDIG` and `USB_DRVVBUS_P*`.
