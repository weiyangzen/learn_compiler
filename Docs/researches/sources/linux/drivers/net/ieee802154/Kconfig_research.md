# Research: sources/linux/drivers/net/ieee802154/Kconfig

## Purpose

This Kconfig file defines the selectable IEEE 802.15.4 low-rate wireless personal area network driver menu and the individual driver configuration symbols for loopback, SPI radios, USB radios, debug support, and the mac802154 simulator.

## Important APIs/Data Structures

- `menuconfig IEEE802154_DRIVERS` gates the whole submenu and depends on `NETDEVICES && IEEE802154`.
- Driver symbols include `IEEE802154_FAKELB`, `IEEE802154_AT86RF230`, `IEEE802154_MRF24J40`, `IEEE802154_CC2520`, `IEEE802154_ATUSB`, `IEEE802154_ADF7242`, `IEEE802154_CA8210`, `IEEE802154_MCR20A`, and `IEEE802154_HWSIM`.
- Dependency clauses select the required bus or stack support, such as `MAC802154`, `SPI`, `USB`, `COMMON_CLK`, `DEBUG_FS`, and `REGMAP_SPI`.
- Help text documents whether each driver can be built as a module and the expected module name.

## Control Flow

- Kernel configuration first exposes `IEEE802154_DRIVERS` when netdevice and IEEE 802.15.4 core support are enabled.
- If the menu is disabled, all nested driver options are skipped.
- Selecting individual symbols controls which objects the local Makefile builds.
- `select REGMAP_SPI` is used for SPI drivers that need the regmap SPI helper without requiring users to select it manually.

## Dependencies

- Core networking and IEEE 802.15.4 symbols: `NETDEVICES`, `IEEE802154`, and usually `MAC802154`.
- Bus/framework symbols: `SPI`, `USB`, `COMMON_CLK`, and `DEBUG_FS`.
- Build integration with the neighboring `Makefile`, which maps these configuration symbols to object files.

## Integration Points

- The selected symbols drive compilation of files in `drivers/net/ieee802154/`.
- The concrete drivers register as SPI, USB, or virtual/mac802154 devices after being compiled in or loaded as modules.
- `IEEE802154_CA8210_DEBUGFS` is an auxiliary option tied to the CA8210 driver rather than a standalone device driver.

## Risks

- Incorrect dependencies can expose a driver without its required bus or mac802154 support, causing build failures.
- Overuse of `select` can force lower-level symbols in configurations that might not otherwise be valid; here it is limited to `REGMAP_SPI` for drivers using that helper.
- The top-level `default y` makes the menu visible/enabled when prerequisites exist, but individual driver defaults remain opt-in unless selected elsewhere.

## Test/Build Signals

- Build signal: enabling each symbol should compile the matching object listed in the Makefile.
- Configuration signal: disabling `IEEE802154_DRIVERS` should suppress all child driver choices.
- Dependency signal: SPI-only drivers should not be selectable without `SPI`, and `IEEE802154_ATUSB` should not be selectable without `USB`.
