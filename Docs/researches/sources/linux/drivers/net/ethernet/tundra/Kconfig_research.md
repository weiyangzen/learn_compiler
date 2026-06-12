# Research: sources/linux/drivers/net/ethernet/tundra/Kconfig

## Purpose
- Defines Kconfig entries for Tundra Ethernet devices and the TSI108 gigabit Ethernet driver.
- Gates visibility and buildability of Tundra Ethernet support behind the `TSI108_BRIDGE` platform dependency.

## Important APIs/Data Structures
- `config NET_VENDOR_TUNDRA` is a vendor menu boolean, defaults to `y`, and depends on `TSI108_BRIDGE`.
- `config TSI108_ETH` is a tristate option named "Tundra TSI108 gigabit Ethernet support" and also depends on `TSI108_BRIDGE`.
- Help text states that module builds produce a module named `tsi108_eth`.

## Control Flow
- If `NET_VENDOR_TUNDRA` is disabled, the Tundra-specific driver prompts are skipped.
- If enabled, `TSI108_ETH` can be selected as built-in, module, or disabled subject to the bridge dependency.
- The resulting `CONFIG_TSI108_ETH` symbol is consumed by the local Makefile to build `tsi108_eth.o`.

## Dependencies
- Depends directly on the architecture/platform symbol `TSI108_BRIDGE`.
- Indirectly depends on the broader networking Kconfig hierarchy that includes this vendor file.

## Integration Points
- Integrates with `drivers/net/ethernet/tundra/Makefile`, where `obj-$(CONFIG_TSI108_ETH)` controls compilation.
- The built driver registers a platform driver named `tsi-ethernet`, so platform device registration must align with the selected config.

## Risks
- The vendor menu and driver both depend on `TSI108_BRIDGE`; platforms without that symbol cannot even see or select the driver.
- Defaulting the vendor menu to `y` only exposes prompts; it does not enable `TSI108_ETH` by itself.
- Any rename of the module or platform driver must be reflected in help text and Makefile/module aliases.

## Test/Build Signals
- Kconfig testing should confirm `TSI108_ETH` is visible only when `TSI108_BRIDGE=y` or otherwise available.
- Build signals are `CONFIG_TSI108_ETH=y` linking the object into the kernel or `CONFIG_TSI108_ETH=m` producing `tsi108_eth.ko`.
- Menuconfig/help output should show the vendor menu and module-name guidance consistently.
