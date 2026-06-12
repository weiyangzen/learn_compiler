# Research: sources/linux/drivers/net/ethernet/marvell/octeon_ep_vf/Kconfig

## Purpose
This Kconfig file exposes the Marvell Octeon PCI Endpoint NIC VF driver as `CONFIG_OCTEON_EP_VF`. It lets the VF driver be built into the kernel or as a module named `octeon_ep_vf`.

## Important APIs/Data Structures
The main symbol is `OCTEON_EP_VF`, a tristate option titled "Marvell Octeon PCI Endpoint NIC VF Driver". Its dependencies are `64BIT` and `PCI`. The help text points to VF driver documentation and describes module naming.

## Control Flow
Kconfig control flow is selection-time evaluation. The symbol is visible only when 64-bit and PCI support are enabled; if selected as `m` or `y`, the Makefile includes the VF driver object.

## Dependencies
The file depends on the kernel Kconfig system and on broader networking driver menu inclusion outside this listed file. The driver itself requires PCI and 64-bit DMA-capable kernel support.

## Integration Points
`CONFIG_OCTEON_EP_VF` is consumed by the VF Makefile as `obj-$(CONFIG_OCTEON_EP_VF) += octeon_ep_vf.o`. It is the build-time gate for all VF source files in this directory.

## Risks
The option only declares `64BIT` and `PCI`; any missing dependency on networking or ethtool infrastructure would surface as compile failures depending on parent Kconfig context. Documentation path correctness matters for users following help text, but does not affect builds.

## Test/Build Signals
Build signals are `CONFIG_OCTEON_EP_VF=y` linking the driver into the kernel, `CONFIG_OCTEON_EP_VF=m` producing `octeon_ep_vf.ko`, and disabled config omitting the objects.
