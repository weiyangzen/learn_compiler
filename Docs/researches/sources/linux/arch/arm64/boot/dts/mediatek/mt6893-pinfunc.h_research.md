# Research: sources/linux/arch/arm64/boot/dts/mediatek/mt6893-pinfunc.h

## Purpose
This header defines the MT6893 SoC pin multiplexing constants used by Linux devicetree sources. It maps each supported pin function for `GPIO0` through `GPIO219` into symbolic constants, allowing board files to describe mux selections using readable names instead of raw encoded numbers.

## Important APIs/Data Structures
The file exposes a uniform macro API:
- `PINMUX_GPIO<n>__FUNC_GPIO<n>` for plain GPIO mode.
- `PINMUX_GPIO<n>__FUNC_<peripheral>` for alternate mux modes.
- Each macro expands to `(MTK_PIN_NO(<n>) | <mode>)`, so the effective data structure is a packed integer containing pin identity and mux mode.

Subsystem coverage is broad and gives a useful picture of the SoC pin fabric:
- Storage and removable media: `MSDC1_*`.
- Display and external output: `DP_TX_HPD`, `DSI1_TE`, `LCM1_RST`.
- Audio fabrics: many `I2S*`, `PCM*`, `AUD_*`, and `VOW_*` options.
- Serial/control buses: `SPI*`, `SCL*`, `SDA*`, `UART`, `PWM`, `CLKM*`.
- RF/connectivity/control signals: `ANT_SEL*`, `CONN_*`, `GPS_*_ELNA_EN`, `SRCLKENAI*`.
- Debug/observation outputs: `DBG_MON_*`.

## Control Flow
This file contains no executable logic. Its operational flow is compile-time data selection:
1. A DTS includes the header.
2. Pin control states choose the relevant `PINMUX_GPIO...` constants.
3. The packed values are emitted into the device tree blob.
4. The MT6893 pinctrl driver decodes and applies them when the kernel configures pad muxing.

The ordering in the file is pin-centric rather than subsystem-centric. Each pin lists its legal modes in ascending selector order, which makes the header a flattened hardware mux matrix.

## Dependencies
The header explicitly depends on `"mt65xx.h"` for `MTK_PIN_NO()`. Beyond that, it depends on the unwritten convention that the mux mode value can be ORed with the encoded pin number to form a binding-compatible constant.

Because the header only exports constants, all semantic interpretation is deferred to devicetree consumers and the MediaTek pinctrl driver.

## Integration Points
This header integrates with:
- MT6893 board DTS/DTSI pinctrl nodes.
- Peripheral pin groups for display, audio, storage, USB, RF, and connectivity blocks.
- Kernel pinctrl code that interprets the packed constants.

The set of functions suggests particularly tight integration with multimedia-heavy board designs: display reset/TE pins, multiple I2S interfaces, modem hot-plug interrupts, GPS front-end enables, and UFS MPHY sideband options near the end of the file.

## Risks
- Many pins expose overlapping display, audio, GPIO, and RF roles; incorrect DTS choices can cause subsystem conflicts that only show up at runtime.
- Several pins repeat conceptually similar roles on different pads, especially `SRCLKENAI*`, `ANT_SEL*`, and audio lanes, which increases the chance of choosing a legal but physically unwired option.
- The header is mechanically large, so maintainers must watch for off-by-one pin numbers or mismatched function selectors during updates.
- The closing comment uses `__MT6893-PINFUNC_H`, while the guard itself is `__MT6893_PINFUNC_H`; that mismatch is harmless to compilation but is a minor maintenance signal that comments were not fully normalized.

## Test/Build Signals
Primary build validation is whether MT6893 devicetree sources preprocess and compile with this header. Macro name collisions, missing include paths, or invalid `MTK_PIN_NO()` definitions would fail early.

Meaningful runtime signals come from peripherals that exercise heavily multiplexed pins:
- eMMC/SDIO on `MSDC1_*`.
- Display timing/reset behavior on `DSI1_TE`, `LCM1_RST`, and `DP_TX_HPD`.
- Audio playback/capture across the `I2S*` and `AUD_*` groups.
- USB role/power signaling through `IDDIG` and `USB_DRVVBUS`.
