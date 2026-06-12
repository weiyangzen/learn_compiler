# Research: sources/linux/drivers/net/ethernet/tehuti/Kconfig

## Purpose

This Kconfig file exposes Tehuti Ethernet driver choices to kernel configuration. It gates the vendor menu behind PCI support and defines separate build options for the legacy `tehuti` 10G driver and the newer `tn40xx` TN40xx adapter driver.

## Important APIs/Data Structures

- `config NET_VENDOR_TEHUTI` is the vendor-level boolean. It defaults to enabled when PCI is available and controls whether the Tehuti-specific driver prompts are visible.
- `config TEHUTI` is a tristate for the legacy Tehuti Networks 10G Ethernet NIC driver.
- `config TEHUTI_TN40` is a tristate for TN40xx-family 10G adapters and selects support infrastructure required by that driver: `PAGE_POOL`, `FW_LOADER`, and `PHYLINK`.
- The help text identifies supported TN40xx adapter families and states that the module name is `tn40xx` when built as a module.

## Control Flow

- The configurator first evaluates `NET_VENDOR_TEHUTI`. If it is disabled, both Tehuti driver prompts are skipped.
- When `NET_VENDOR_TEHUTI` is enabled, users or defconfigs can choose either or both tristate drivers.
- Selecting `TEHUTI_TN40` pulls in page-pool allocation, firmware loading, and phylink infrastructure so `tn40.c`, `tn40_mdio.c`, and `tn40_phy.c` can compile and run.

## Dependencies

- All Tehuti options depend on PCI.
- `TEHUTI_TN40` depends on the selected infrastructure symbols it selects at configuration time rather than relying on callers to know those dependencies.
- The companion `Makefile` maps `CONFIG_TEHUTI` to `tehuti.o` and `CONFIG_TEHUTI_TN40` to `tn40xx.o`.

## Integration Points

- Kernel menu integration is the `NET_VENDOR_TEHUTI` vendor subsection under Ethernet drivers.
- Build integration is through symbol names consumed by `sources/linux/drivers/net/ethernet/tehuti/Makefile`.
- Runtime integration is indirect: enabling these symbols causes PCI driver modules to be built and registered by the corresponding C files.

## Risks

- The vendor option only hides prompts; disabling it does not represent a runtime feature switch.
- `TEHUTI` and `TEHUTI_TN40` are independent drivers. Enabling both can build two Tehuti PCI drivers, so PCI ID ownership must remain distinct in the C sources.
- `TEHUTI_TN40` relies on firmware loading and phylink. Missing firmware at runtime can still prevent useful device operation even when the build succeeds.

## Test/Build Signals

- Configuration signal: `NET_VENDOR_TEHUTI=y` makes the two driver options visible.
- Build signal: `CONFIG_TEHUTI=m` should produce the `tehuti` module, and `CONFIG_TEHUTI_TN40=m` should produce the `tn40xx` module.
- Dependency signal: selecting `TEHUTI_TN40` should also enable the selected `PAGE_POOL`, `FW_LOADER`, and `PHYLINK` symbols.
