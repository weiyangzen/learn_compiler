# Research: sources/linux/arch/arm64/boot/dts/mediatek/mt6878-pinfunc.h

## Purpose
This header is a MediaTek pin multiplexing definition table for the MT6878 SoC device tree. It assigns symbolic names to every legal alternate function selection for pins `GPIO0` through `GPIO195`, so DTS authors can reference mux settings symbolically instead of hard-coding packed integers.

## Important APIs/Data Structures
The file is entirely macro-based. The core pattern is `PINMUX_GPIO<n>__FUNC_<signal>`, and each macro expands to `(MTK_PIN_NO(<n>) | <mode>)`. That encoding implies a compact data representation where the pin number and function selector are merged into one constant.

Important structure families visible in the file:
- Default GPIO mode macros such as `PINMUX_GPIO0__FUNC_GPIO0`.
- Alternate mux mode macros for subsystems including SPI, I2S, DMIC, UART, MSDC, UFS MPHY, USB role signals, modem interrupts, antenna selection, JTAG, camera flash/reference, and debug monitor outputs.
- Repeated per-pin mode slots where mode `0` is GPIO and higher values select peripheral ownership.

## Control Flow
There is no runtime control flow in this header. Its practical flow is declarative:
1. A DTS or DTSI file includes this header.
2. Board data chooses one macro per configured pin state.
3. The chosen macro value is emitted into the devicetree.
4. The MediaTek pinctrl driver later interprets the packed value and programs the hardware mux accordingly.

Within the file itself, the only logic is the consistent numeric composition of pin number plus function mode. The header begins with low-numbered AO, JTAG, and mixed-control pins and ends with high-numbered storage/audio/USB-related pins such as `MSDC0_DAT*`, `IDDIG`, `USB_DRVVBUS`, `VBUSVALID`, and `I2SIN4_*`.

## Dependencies
The only explicit dependency is `#include "mt65xx.h"`, which supplies `MTK_PIN_NO()`. This file therefore depends on the common MediaTek pin-number encoding contract defined outside the header.

The macro namespace also assumes downstream consumers understand the MediaTek pinctrl convention that the low bits encode mux mode while the higher portion encodes the pin identity.

## Integration Points
This header integrates with:
- Devicetree source files for MT6878 boards and reference designs.
- MediaTek pinctrl bindings that accept packed pin-function constants.
- Peripheral node pin state definitions for audio, SPI, storage, USB OTG, modem, connectivity, and debug routing.

The signal inventory shows the SoC-level integration surface: touch panel always-on GPIOs, SCP/SPM/SSPM/MCUPM JTAG options, connectivity MCU pins, modem UART/interrupt signals, GPS ELNA controls, camera pins, and storage buses. That makes this header a central coordination point between board wiring and kernel pinctrl configuration.

## Risks
- Function-selection errors are silent at compile time because all options are plain integer macros; picking the wrong macro still builds.
- Shared pins expose many mutually exclusive roles, so board DTS files can accidentally steal a pin from another subsystem.
- Reused signal names such as `IDDIG`, `USB_DRVVBUS`, `VBUSVALID`, and debug monitor outputs appear on multiple pins, which raises ambiguity during board bring-up.
- The file is long and mechanically repetitive, so copy/paste mistakes in pin number or mode value would be hard to spot by inspection alone.
- Because the encoding relies on `MTK_PIN_NO() | mode`, any change in the underlying bit layout would affect every constant.

## Test/Build Signals
Build-time signal is limited to preprocessing/parsing: the header should compile cleanly when included by MT6878 DTS files, and unresolved `MTK_PIN_NO()` or duplicate macro names would fail builds.

Runtime validation is indirect:
- Successful boot with expected peripheral ownership indicates correct mux selection.
- Device-specific bring-up failures often point back to wrong pinmux choices in DTS.
- Storage, USB OTG role detection, audio paths, JTAG access, and modem/connectivity interfaces are high-value smoke tests because they are heavily represented in this header.
