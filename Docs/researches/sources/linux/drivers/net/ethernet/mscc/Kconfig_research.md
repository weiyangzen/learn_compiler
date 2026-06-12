# Research: sources/linux/drivers/net/ethernet/mscc/Kconfig

## Purpose
This Kconfig file defines the Microsemi Ethernet vendor menu and the Ocelot switch library and platform switch driver symbols.

## Important APIs/data structures
The file defines `NET_VENDOR_MICROSEMI`, `MSCC_OCELOT_SWITCH_LIB`, and `MSCC_OCELOT_SWITCH`. The library symbol is tristate, selects `NET_DEVLINK`, `REGMAP_MMIO`, `PACKING`, and `PHYLINK`, and depends on optional PTP clock support. The platform switch driver symbol selects the library and `GENERIC_PHY`, and depends on switchdev, OF, MMIO support, bridge compatibility, and optional PTP clock support.

## Control flow
Kconfig first exposes the vendor menu through `NET_VENDOR_MICROSEMI`. If enabled, the hidden `MSCC_OCELOT_SWITCH_LIB` symbol can be selected by consumers, while the prompted `MSCC_OCELOT_SWITCH` option enables the VSC7514/Ocelot switch driver and automatically selects the shared library.

## Dependencies
The library depends on `PTP_1588_CLOCK_OPTIONAL` and selects subsystem helpers used by the Ocelot code. The platform driver adds `BRIDGE || BRIDGE=n`, `NET_SWITCHDEV`, `HAS_IOMEM`, and `OF` dependencies.

## Integration points
This file is the configuration entry point for the Ocelot switch support used both by switchdev and DSA-style consumers. It coordinates with the local Makefile, which builds `mscc_ocelot_switch_lib.o` and `mscc_ocelot.o` according to these symbols.

## Risks
The comments note that users of the library should depend on `NET_SWITCHDEV`, `HAS_IOMEM`, and `BRIDGE`; the hidden library itself does not enforce all consumer requirements. Missing dependencies in a consumer can produce link or runtime feature gaps.

Changing selected helper libraries can break build coverage for devlink, regmap MMIO, packing helpers, or phylink. The bridge dependency expression preserves builds where bridge support is disabled.

## Test/build signals
Build signals include menu visibility under the Microsemi vendor menu, successful library-only builds for consumers that select `MSCC_OCELOT_SWITCH_LIB`, successful platform switch builds for `MSCC_OCELOT_SWITCH`, and correct behavior with `BRIDGE=y` and `BRIDGE=n` configurations.
