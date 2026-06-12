# Research: sources/linux/drivers/phy/realtek/Makefile

## Purpose
This Makefile maps Realtek PHY Kconfig symbols to their USB2 and USB3 driver object files.

## Important APIs/Data Structures
- `obj-$(CONFIG_PHY_RTK_RTD_USB2PHY) += phy-rtk-usb2.o`
- `obj-$(CONFIG_PHY_RTK_RTD_USB3PHY) += phy-rtk-usb3.o`

## Control Flow
There is no runtime control flow. kbuild includes objects according to the configured tristate values.

## Dependencies
- Depends on symbols declared in `sources/linux/drivers/phy/realtek/Kconfig`.
- Object-level dependencies are in the C files and include generic PHY, USB common, OF, debugfs, nvmem, and platform APIs.

## Integration Points
- Connects Realtek USB2 and USB3 PHY configuration options to the corresponding source files.
- Participates in the parent PHY driver build.

## Risks
- Symbol or filename drift would silently omit a driver from builds.
- The file has no conditional grouping beyond the Kconfig symbols, so configuration correctness is entirely delegated to Kconfig.

## Test/Build Signals
- Build signal: enabled USB2 config should produce `phy-rtk-usb2.o`.
- Build signal: enabled USB3 config should produce `phy-rtk-usb3.o`.
- Module/built-in selection should follow the tristate value of each config.
