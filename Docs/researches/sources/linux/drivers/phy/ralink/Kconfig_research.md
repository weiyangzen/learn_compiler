# Research: sources/linux/drivers/phy/ralink/Kconfig

## Purpose
This Kconfig file declares build-time options for Ralink/MediaTek PHY drivers in this directory. It exposes separate options for the MT7621 PCIe PHY and the Ralink USB PHY.

## Important APIs/Data Structures
- `config PHY_MT7621_PCI` is a tristate option for the MediaTek MT7621 PCI PHY driver.
- `config PHY_RALINK_USB` is a tristate option for the USB PHY found on RT3352, MT7620, MT7628, and MT7688.
- Both options select `GENERIC_PHY`; `PHY_MT7621_PCI` also selects `REGMAP_MMIO`, and `PHY_RALINK_USB` selects `MFD_SYSCON`.

## Control Flow
There is no runtime control flow. Kconfig evaluates dependencies and selected symbols during kernel configuration. Enabled symbols feed the directory Makefile to build the corresponding object files.

## Dependencies
- `PHY_MT7621_PCI` depends on `(RALINK && OF) || COMPILE_TEST`.
- `PHY_RALINK_USB` depends on `RALINK || COMPILE_TEST` and `HAS_IOMEM`.
- Both entries are part of the PHY driver Kconfig hierarchy and assume generic PHY framework availability through `select GENERIC_PHY`.

## Integration Points
- Integrates with `sources/linux/drivers/phy/ralink/Makefile`, where the symbols select `phy-mt7621-pci.o` and `phy-ralink-usb.o`.
- Makes these drivers available to Ralink platform builds and compile-test builds.

## Risks
- `PHY_MT7621_PCI` depends on OF for real Ralink builds, but `PHY_RALINK_USB` does not explicitly depend on OF despite its driver using OF match and phandle parsing.
- The help text for `PHY_MT7621_PCI` ends with a comma, which is harmless but incomplete documentation.
- Kconfig selects framework symbols but cannot validate required DT properties.

## Test/Build Signals
- Build signal: enabling each config should compile the corresponding object from the Makefile.
- Configuration signal: `COMPILE_TEST` should allow non-Ralink build coverage where dependencies permit.
- Runtime signal is indirect: selected symbols must match DT compatibles used by platform device enumeration.
