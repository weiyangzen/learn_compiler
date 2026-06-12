# Research: sources/linux/drivers/net/ethernet/meta/Kconfig

## Purpose
This Kconfig file introduces the Meta Platforms Ethernet vendor menu and the `FBNIC` driver option for the Meta Platforms Host Network Interface.

## Important APIs/Data Structures
`config NET_VENDOR_META` is a boolean vendor gate defaulting to yes and controls whether Meta-specific Ethernet driver questions are shown. `config FBNIC` is a tristate driver option with architecture and feature dependencies and selects supporting subsystems: `NET_DEVLINK`, `PAGE_POOL`, `PCS_XPCS`, `PHYLINK`, and `PLDMFW`.

## Control Flow
Kconfig evaluation first presents the vendor gate. If enabled, the `FBNIC` option becomes visible only when dependencies are satisfied: 64-bit or compile-test, not S390, `MAX_SKB_FRAGS < 22`, `PCI_MSI`, and optional PTP clock support. Selecting it as module names the module `fbnic`.

## Dependencies
The file depends on the kernel Kconfig language and symbols from PCI, PTP, networking, PHYLINK, PCS, page-pool, and firmware update subsystems. The `MAX_SKB_FRAGS` constraint reflects driver assumptions about scatter/gather limits.

## Integration Points
The symbol `CONFIG_FBNIC` is consumed by the Meta Makefiles to descend into `fbnic/` and build `fbnic.o`. The selected symbols ensure required APIs are available to source files such as devlink, page-pool TX/RX, PHYLINK/PCS, and PLDM firmware support.

## Risks
Dependency mismatches can either hide the driver unexpectedly or allow builds on unsupported platforms. The `select` statements force subsystem inclusion, so selected dependencies must remain valid and non-conflicting. The module name in help must match the Makefile target.

## Test/Build Signals
Build signals include `CONFIG_NET_VENDOR_META=y` exposing `FBNIC`, `CONFIG_FBNIC=m` producing `fbnic.ko`, and compile-test builds respecting `!S390`, `PCI_MSI`, PTP optional clock, and `MAX_SKB_FRAGS` constraints.
