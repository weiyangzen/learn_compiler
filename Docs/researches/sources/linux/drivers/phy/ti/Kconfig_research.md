# Research: sources/linux/drivers/phy/ti/Kconfig

## Purpose

`drivers/phy/ti/Kconfig` defines the configuration menu entries for TI PHY drivers. It controls which TI platform PHY drivers can be selected, their architecture and subsystem dependencies, and the common helper subsystems selected automatically for each driver.

The file is build metadata rather than executable code, but it determines which source files in `drivers/phy/ti` are compiled by the matching Makefile.

## Important APIs And Data Structures

Each `config` entry defines a Kconfig symbol used by the build system. Important symbols in this file are `PHY_DA8XX_USB`, `PHY_DM816X_USB`, `PHY_AM654_SERDES`, `PHY_J721E_WIZ`, `OMAP_CONTROL_PHY`, `OMAP_USB2`, `TI_PIPE3`, `PHY_TUSB1210`, `TWL4030_USB`, and `PHY_TI_GMII_SEL`.

Most visible entries are `tristate`, allowing built-in, module, or disabled builds. `PHY_TI_GMII_SEL` is tristate but has no prompt, so it is selected by other configuration rather than directly chosen from the menu.

Dependency clauses restrict symbols to relevant SoC families or compile-test builds. Select clauses pull in common frameworks such as `GENERIC_PHY`, `USB_PHY`, `MFD_SYSCON`, `COMMON_CLK`, `MULTIPLEXER`, `REGMAP_MMIO`, `MUX_MMIO`, `OMAP_CONTROL_PHY`, and `REGMAP`.

## Control Flow

Kconfig evaluation starts when the kernel configuration is generated. A user or defconfig selects visible PHY options, Kconfig checks `depends on` expressions, and enabled entries select required helper symbols.

The resulting `.config` values are consumed by `drivers/phy/ti/Makefile`, which maps enabled symbols to object files. For example, `CONFIG_OMAP_USB2` enables `phy-omap-usb2.o`, and `CONFIG_PHY_J721E_WIZ` enables `phy-j721e-wiz.o`.

## Dependencies

The entries depend on architecture symbols such as `ARCH_DAVINCI_DA8XX`, `ARCH_OMAP2PLUS`, and `ARCH_K3`, or on `COMPILE_TEST` for broader build coverage. USB-related PHYs depend on `USB_SUPPORT`, `USB_ULPI_BUS`, or `USB_MUSB_OMAP2PLUS` as appropriate.

Several drivers depend on device-tree and MMIO infrastructure, such as `OF`, `OF_ADDRESS`, `HAS_IOMEM`, and `COMMON_CLK`. TWL4030 additionally depends on regulator and MUSB/TWL core symbols and includes a guard against invalid built-in/module combinations with USB gadget support.

## Integration Points

This file integrates with `drivers/phy/ti/Makefile` through matching `CONFIG_*` symbols. It also integrates with higher-level architecture defconfigs and board configurations that select the relevant TI SoC and USB/PHY support.

The `select` lines integrate TI PHY drivers with shared kernel frameworks. For instance, drivers using the generic PHY framework select `GENERIC_PHY`, USB transceiver style drivers select `USB_PHY`, and SerDes wrappers select mux and regmap helpers.

## Risks

Kconfig `select` bypasses dependency checks of the selected symbol's own dependencies, so selected helper frameworks must remain safe under the listed architecture and compile-test constraints.

Changing a dependency can make a driver disappear from expected defconfigs or become buildable in unsupported configurations. This is especially sensitive for USB PHYs where host/gadget/module relationships matter.

The unprompted `PHY_TI_GMII_SEL` symbol depends on other Kconfig paths to enable it. If those selectors are removed elsewhere, the Makefile object will no longer build even though the entry remains.

## Test And Build Signals

Build signals include `olddefconfig` or `menuconfig` accepting the symbols without dependency warnings, and the corresponding objects being included by `drivers/phy/ti/Makefile` when each symbol is enabled.

Compile-test signals include enabling each prompt under `COMPILE_TEST` where allowed and verifying that selected helper frameworks provide all required symbols.

Configuration sanity signals include `OMAP_USB2` selecting `OMAP_CONTROL_PHY` for OMAP builds, TWL4030 avoiding invalid gadget/module combinations, and K3 SerDes options selecting mux and regmap support.
