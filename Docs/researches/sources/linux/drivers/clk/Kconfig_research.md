# Research: sources/linux/drivers/clk/Kconfig

## Purpose
Defines the top-level Linux clock framework Kconfig surface. It introduces capability booleans such as `HAVE_CLK`, `HAVE_CLK_PREPARE`, and `HAVE_LEGACY_CLK`, then exposes `COMMON_CLK` as the central switch for the common clock framework and pulls in platform-specific submenus like `drivers/clk/versatile/Kconfig`.

## Important APIs/Data Structures
- Kconfig symbols: `HAVE_CLK`, `HAVE_CLK_PREPARE`, `HAVE_LEGACY_CLK`, `COMMON_CLK`.
- Dependency/select relationships: `COMMON_CLK` selects `HAVE_CLK_PREPARE`, `HAVE_CLK`, and `RATIONAL`.
- Source inclusion: `source "drivers/clk/versatile/Kconfig"` demonstrates how subtrees extend the clock menu.

## Control Flow
Kconfig evaluation starts with capability booleans, then conditionally exposes `menuconfig COMMON_CLK`. When `COMMON_CLK` is enabled, the file contributes many individual driver options, each guarded by architecture, bus, or subsystem dependencies. This file does not execute runtime code, but it controls whether downstream clock framework objects and drivers are compiled at all.

## Dependencies
- Depends on Kconfig infrastructure and architecture/subsystem symbols such as `MFD_WM831X`, `SPI`, `I2C`, `OF`, `ARM_SCMI_PROTOCOL`, and many others.
- `COMMON_CLK` depends on `!HAVE_LEGACY_CLK`.
- Multiple entries select regmap transport helpers such as `REGMAP_SPI` and `REGMAP_I2C`.

## Integration Points
- Gates compilation of `drivers/clk/Makefile` objects through `CONFIG_COMMON_CLK` and driver-specific config symbols.
- Establishes the policy boundary between legacy platform clock implementations and the common clock framework.
- Feeds menu entries for vendor clock drivers later instantiated via OF providers, platform drivers, or subsystem registration code.

## Risks
- Mis-set dependencies can silently exclude entire driver families from builds.
- `HAVE_LEGACY_CLK` and `COMMON_CLK` are mutually exclusive; legacy architecture code can block CCF adoption if not migrated.
- The file is large and centralized, so poorly scoped symbol changes can ripple into many architectures.

## Test/Build Signals
- Build signal is primarily `make menuconfig`/`oldconfig` visibility and whether `CONFIG_COMMON_CLK` or vendor symbols appear.
- Successful enablement is reflected by objects in [sources/linux/drivers/clk/Makefile](/home/sansha-2/Github/learn_compiler/sources/linux/drivers/clk/Makefile).
- No direct runtime tests live here; validation is indirect through successful compile/link of selected clock drivers.
