# Research: sources/linux/drivers/phy/amlogic/Kconfig

## Purpose

This file defines configuration options for Amlogic/Meson PHY drivers, covering HDMI TX, USB2, USB3/PCIe combo PHYs, PCIe PHYs, and MIPI D-PHY analog/digital blocks across Meson8, GX, G12A, and AXG families.

## Important APIs/Data Structures

- `PHY_MESON8_HDMI_TX` selects `MFD_SYSCON` for Meson8 HDMI TX PHY support.
- `PHY_MESON8B_USB2`, `PHY_MESON_GXL_USB2`, and `PHY_MESON_G12A_USB2` select `GENERIC_PHY` and regmap MMIO where needed.
- `PHY_MESON_G12A_USB3_PCIE`, `PHY_MESON_AXG_PCIE`, and MIPI/PCIe analog symbols build combo or PCIe-specific PHYs.
- MIPI D-PHY symbols select `GENERIC_PHY_MIPI_DPHY` where the generic MIPI helper is needed.

## Control Flow

- The file declares one tristate symbol per Amlogic PHY driver.
- Most symbols default to `ARCH_MESON` and allow `COMPILE_TEST`.
- The companion Makefile maps each symbol to its driver object.

## Dependencies

- Common dependencies include `OF`, `ARCH_MESON || COMPILE_TEST`, `USB_SUPPORT` for USB PHYs, `ARM` for Meson8 HDMI, `MFD_SYSCON` for syscon-backed analog blocks, `GENERIC_PHY`, `REGMAP_MMIO`, and `GENERIC_PHY_MIPI_DPHY`.

## Integration Points

- Sourced by the top-level PHY Kconfig.
- Controls build entries in `drivers/phy/amlogic/Makefile`.
- Runtime binding is handled by the individual driver source files and their device tree compatibles.

## Risks

- Combo PHY symbols must select the right common helpers or downstream USB/PCIe/MIPI users will fail at build or probe time.
- Defaults to `ARCH_MESON` increase built-in coverage on Meson platforms but can enlarge kernels if dependencies are too broad.
- Analog and digital MIPI blocks have separate symbols, so board configs must enable the correct pair for their hardware path.

## Test/Build Signals

- Enabling each symbol should build its corresponding Amlogic PHY object.
- `COMPILE_TEST` randconfig builds should catch missing dependency declarations.
- Meson platform boot logs and PHY provider registration validate runtime integration.
