# Research: sources/linux/drivers/net/ethernet/litex/Kconfig

## Purpose
This Kconfig file adds the LiteX Ethernet vendor menu and the LiteEth driver option. It controls whether the configurator shows LiteX network device choices and whether `litex_liteeth.c` can be built.

## Important APIs/Data Structures
- `config NET_VENDOR_LITEX` is a boolean vendor gate, defaults to `y`, and only affects visibility of LiteX device options.
- `config LITEX_LITEETH` is a tristate driver symbol for LiteX LiteEth Ethernet support.
- `LITEX_LITEETH` depends on `OF` and `HAS_IOMEM`, reflecting device-tree discovery and MMIO register access.

## Control Flow
Kconfig evaluation first presents `NET_VENDOR_LITEX`. If it is enabled, the `if NET_VENDOR_LITEX` block exposes `LITEX_LITEETH`. The driver can then be built in, built as a module, or omitted according to the tristate selection and dependencies.

## Dependencies
- Depends on Kconfig infrastructure from the parent Ethernet menu.
- Driver selection requires Open Firmware/device tree support and MMIO support.
- The Makefile in the same directory consumes `CONFIG_LITEX_LITEETH`.

## Integration Points
- Reached from the parent Ethernet Kconfig via the LiteX vendor source entry.
- `CONFIG_NET_VENDOR_LITEX` gates entry into `drivers/net/ethernet/litex/`.
- `CONFIG_LITEX_LITEETH` maps to `litex_liteeth.o` in the local Makefile.

## Risks
- Because `NET_VENDOR_LITEX` defaults to `y`, LiteX questions remain visible unless explicitly disabled, but no driver is built unless `LITEX_LITEETH` is selected.
- Missing PHY, interrupt, or buffer resource dependencies are not represented here; those are runtime/device-tree requirements handled by the driver.
- `LITEX_LITEETH` does not select helper libraries, so required helpers must already be available under its dependencies.

## Test/Build Signals
- `make menuconfig` should show "LiteX devices" and, when enabled, "LiteX Ethernet support".
- `CONFIG_LITEX_LITEETH=y` should build the driver into the kernel; `m` should build it as a module.
- Dependency tests should confirm the symbol is hidden or unavailable without `OF` or `HAS_IOMEM`.
