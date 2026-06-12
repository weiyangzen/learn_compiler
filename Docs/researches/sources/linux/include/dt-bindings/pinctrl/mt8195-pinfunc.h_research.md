# Research: sources/linux/include/dt-bindings/pinctrl/mt8195-pinfunc.h

## Purpose

This header defines MediaTek MT8195 device-tree pin function constants. It gives board DTS files symbolic names for GPIO and alternate mux selections on MT8195 pads.

The file is a binding definition only. It provides preprocessor constants and does not implement pinctrl behavior directly.

## Important APIs/Data Structures

- Include guard: `__MT8195_PINFUNC_H`.
- Dependency include: `"mt65xx.h"`.
- Core macro shape: `PINMUX_GPIO<n>__FUNC_<function> (MTK_PIN_NO(<n>) | <mode>)`.
- Pin coverage: GPIO0 through GPIO143.
- Macro inventory: 806 `PINMUX_` constants: 144 mode-0 GPIO selections and 662 alternate-function selections.
- Mode slots: mux values range from 0 through 7, with GPIO as mode 0 for every pin and sparse alternate functions per pin.
- Prominent function families include debug monitor signals, I2C `SCL`/`SDA`, PWM, MSDC, DPI/DGI display, I2SO/I2SIN/ISI/ISO audio-style signals, TDMIN, SCP/SCP SPI/JTAG, DMIC, UART, GBE Ethernet, HDMI/eDP/DP hotplug and power sideband pins, LVTS, camera clocks/resets, APU/ADSP/CCU/IPU JTAG, and SPINOR/SNFI-related SPI functions.

## Control Flow

There is no runtime control flow. The include guard prevents duplicate macro definitions, and the rest of the file is a flat list of constants. Consumers place these constants in device-tree pinmux arrays; the encoded value is the `MTK_PIN_NO()` result combined with the selected hardware mode number.

## Dependencies

The file depends directly on `mt65xx.h` for the `MTK_PIN_NO()` encoding helper. Correct operation depends on MT8195 pinctrl driver data and hardware mux tables matching these constants.

The header does not depend on runtime kernel APIs, structures, or functions.

## Integration Points

MT8195 board and SoC device-tree files include this header for pinctrl state definitions. The constants bridge DTS descriptions to the MediaTek pinctrl driver's mux programming for display, audio, storage, network, serial, sensor, debug, and sideband interfaces.

As a public dt-binding file, the macro names and encoded values are externally visible ABI for device-tree sources.

## Risks

- MT8195 has many high-speed and sideband function families; selecting the wrong symbolic alternate function can produce a valid build with nonfunctional hardware.
- Sparse mode definitions make hand-authored numeric pinmux values dangerous.
- Similar names such as DP/eDP/HDMI hotplug, DGI/DPI, I2SO/I2SIN/ISI/ISO, and multiple JTAG domains increase review risk.
- The closing comment uses `__MT8195-PINFUNC_H` while the guard macro is `__MT8195_PINFUNC_H`; this is cosmetic but inconsistent.
- Any symbol removal, rename, or encoded value change can break existing MT8195 DTS users.

## Test/Build Signals

Build validation should include DTS preprocessing for MT8195 boards, dtc/dt-schema checks on pinctrl nodes, and compile failures for undefined `PINMUX_` references. Runtime validation is board-specific: boot logs should show successful pinctrl state application, and peripherals using MT8195 mux groups such as I2C, SPI, MSDC, display, audio, GBE, HDMI/DP/eDP sideband, SCP, and debug functions should operate on the intended pads.
