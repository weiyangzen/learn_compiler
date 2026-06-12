# Research: sources/linux/drivers/phy/realtek/Kconfig

## Purpose
This Kconfig file declares Realtek RTD USB2 and USB3 PHY transceiver driver options. It gates them under `ARCH_REALTEK || COMPILE_TEST`.

## Important APIs/Data Structures
- `config PHY_RTK_RTD_USB2PHY` controls the Realtek RTD USB2 PHY driver.
- `config PHY_RTK_RTD_USB3PHY` controls the Realtek RTD USB3 PHY driver.
- Both are tristate symbols and select `GENERIC_PHY`, `USB_PHY`, and `USB_COMMON`.

## Control Flow
There is no runtime control flow. Kernel configuration determines which symbols are enabled, and the directory Makefile maps those symbols to object files.

## Dependencies
- Both options depend on `USB_SUPPORT`.
- The enclosing conditional requires Realtek architecture support or compile-test mode.
- The selected USB and generic PHY framework symbols are required by the C drivers.

## Integration Points
- Integrates with `sources/linux/drivers/phy/realtek/Makefile`.
- Enables platform drivers that initialize Synopsys DWC3 PHY parameters on Realtek DHC RTD SoCs.

## Risks
- The C files use OF, debugfs, syscon, nvmem, and MMIO helpers, but Kconfig only states USB support and selected PHY/USB common symbols; compile coverage depends on broader kernel defaults.
- No per-driver dependency differentiates debugfs or nvmem because those APIs are optional/stubbed or selected elsewhere.

## Test/Build Signals
- Build signal: enabling `PHY_RTK_RTD_USB2PHY` should compile `phy-rtk-usb2.o`.
- Build signal: enabling `PHY_RTK_RTD_USB3PHY` should compile `phy-rtk-usb3.o`.
- Compile-test signal: non-Realtek builds with `COMPILE_TEST` should catch syntax and API drift.
