# Research: sources/linux/include/dt-bindings/pinctrl/mt8192-pinfunc.h

## Purpose

This header provides the MediaTek MT8192 pin function binding constants for device-tree pinmux configuration. It maps each supported GPIO pin/function choice to the encoded value expected by the MediaTek pinctrl binding.

The file is a static binding table. It contains no algorithms, register writes, or driver entry points.

## Important APIs/Data Structures

- Include guard: `__MT8192_PINFUNC_H`.
- Dependency include: `"mt65xx.h"`.
- Core macro shape: `PINMUX_GPIO<n>__FUNC_<function> (MTK_PIN_NO(<n>) | <mode>)`.
- Pin coverage: GPIO0 through GPIO219.
- Macro inventory: 1111 `PINMUX_` constants: 220 mode-0 GPIO selections and 891 alternate-function selections.
- Mode slots: encoded mux modes range from 0 through 7. GPIO mode 0 exists for every pin; alternate modes are pin-specific and sparse.
- Major function groups include debug monitor signals, I2S audio, PWM, I2C `SCL`/`SDA`, antenna selection, SRCLKENAI, CLKM, SCP, SPI, MSDC, PCM, DPI display, TDM, DMIC, ADSP/APU/SCP/JTAG, connectivity/modem, and PCIe/USB-related pins.

## Control Flow

There is no runtime control flow. Inclusion is protected by an include guard, then the preprocessor exposes macro constants. Device-tree sources choose constants, and each constant carries the pin number and mux mode as a single encoded integer.

## Dependencies

The direct dependency is `mt65xx.h` for `MTK_PIN_NO()`. Correct use also depends on the MT8192 pinctrl driver and SoC hardware agreeing with the pin numbering and mode values declared here.

No types or functions from other subsystems are referenced.

## Integration Points

The primary integration point is MT8192 DTS/DTSI pinctrl state definitions. These constants are consumed by device-tree compilation and later by the MediaTek pinctrl driver when applying pin states during boot or peripheral probe.

Because it is a dt-binding header, it also integrates with external board trees and downstream kernels that include these symbolic names.

## Risks

- The table is large, so off-by-one pin numbers and incorrect mux mode values are easy to miss in review.
- Several buses appear in multiple alternate placements, such as SPI banks, I2S instances, SCP SPI, and I2C lines; incorrect selection may compile but fail electrically.
- Sparse alternate modes mean consumers must use defined constants rather than synthesizing values.
- The header's values must remain synchronized with MT8192 pinctrl driver data and hardware documentation.
- Binding compatibility makes macro removal, rename, or numeric changes risky for existing DTS users.

## Test/Build Signals

Expected build signals include successful device-tree preprocessing, no undefined macro errors for MT8192 pinctrl nodes, and dtc/dt-schema validation of board DTS files. Runtime signals include pinctrl state application during boot and working MT8192 peripherals for representative mux families such as I2C, SPI, I2S, MSDC, DPI, USB/PCIe sideband, SCP, and debug/JTAG paths.
