# Research: sources/linux/arch/arm64/boot/dts/mediatek/mt8167-pinfunc.h

## Purpose
This header supplies devicetree pinmux constants for the MT8167 SoC. It describes alternate functions for pins `0` through `124`, using a more descriptive naming style that embeds both the pin number and the primary pad name, such as `MT8167_PIN_0_EINT0__FUNC_GPIO0`.

## Important APIs/Data Structures
The exported API is a large set of preprocessor macros following this pattern:
- `MT8167_PIN_<n>_<pad>__FUNC_<signal>`
- Expansion form: `(MTK_PIN_NO(<n>) | <mode>)`

Important structural traits visible in the file:
- Pin names often include their default external interrupt identity, e.g. `EINT0`, which documents the pad’s primary role.
- Many pads expose cross-domain reuse between display (`DPI_*`), audio (`I2S*`, `TDM_*`, `SPDIF_*`), connectivity (`CONN_MCU_*`, `ANT_SEL*`), storage (`MSDC*`, NAND-style `N*` signals), UART, and PWM.
- Dedicated always-special pins appear later in the file, including `PWRAP_SPI0_*`, `RTC32K_CK`, `WATCHDOG`, `SRCLKENA`, HDMI/CEC pins, and full `MSDC0` storage pads.

## Control Flow
There is no runtime branching or algorithm here. The header participates in a static configuration flow:
1. MT8167 DTS files include the header from `dt-bindings`.
2. Pinctrl state entries pick the macros matching the board wiring.
3. The resulting encoded constants are compiled into the DTB.
4. Kernel pinctrl code consumes those values to program mux registers.

The file itself is organized as a catalog of pin-local mode tables. Early pins are highly multiplexed general-purpose pads, while later pins increasingly represent dedicated system, power-wrap, storage, and HDMI-related interfaces.

## Dependencies
The header explicitly includes `<dt-bindings/pinctrl/mt65xx.h>`, so it depends on the standard MediaTek DT binding definition of `MTK_PIN_NO()`.

It also depends on downstream pinctrl bindings expecting the packed `pin-number OR mux-mode` representation. No other data structures or helper macros are defined locally.

## Integration Points
This file integrates with:
- MT8167 devicetree pinctrl declarations.
- Board-level bring-up for display, audio, Ethernet-like external interface signals (`EXT_*`), storage, PMIC power wrap, and HDMI.
- MediaTek kernel pinctrl infrastructure that decodes the symbolic constants.

Compared with the newer MT68xx headers, this one exposes a more heterogeneous pad set, including explicit NAND-compatible alternate functions (`NCLE`, `NCEB*`, `NLD*`, `NWEB`) and HDMI sideband pins. That makes it useful for understanding older MT8167 board variants with broader reuse of package pins.

## Risks
- The descriptive macro names are readable but long, which makes typo-based DTS mistakes likely.
- Some pins present very different peripheral roles on the same pad, such as display versus serial versus connectivity debug, so an incorrect selection can break unrelated hardware blocks.
- Multiple alternate functions appear to support the same conceptual endpoint on different pads, especially audio clocks/data and `ANT_SEL*`; choosing a valid but non-routed pin is a real integration risk.
- Because the file mixes generic GPIO/EINT pads with highly specialized pads, copy-paste reuse across boards can accidentally pull in unsupported functions.

## Test/Build Signals
Build-time confidence comes from successful DTS preprocessing and DTB generation using the MT8167 binding include path.

Runtime signals should focus on subsystems with dense mux sharing:
- Display output paths using `DPI_*`.
- Audio paths across `I2S`, `TDM`, and `SPDIF`.
- PMIC communication on `PWRAP_SPI0_*`.
- Storage and boot-media behavior on `MSDC0_*`.
- HDMI sideband behavior on `CEC`, `HTPLG`, `HDMISCK`, and `HDMISD`.
