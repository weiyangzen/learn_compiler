# Research: sources/linux/drivers/infiniband/hw/usnic/Kconfig

## Purpose
This Kconfig entry controls whether the Cisco VIC usNIC verbs driver can be built. It advertises the feature as low-level verbs support for Cisco Virtual Interface Cards.

## Important APIs/Data Structures
The important symbol is `CONFIG_INFINIBAND_USNIC`, a tristate that can build the driver into the kernel, build it as a module, or disable it. It selects `ENIC`, `NET_VENDOR_CISCO`, and `PCI_IOV`.

## Control Flow
Kconfig has declarative dependency flow. The symbol is visible only when networking, Ethernet, IPv4, PCI, Intel IOMMU, and InfiniBand user access requirements are met.

## Dependencies
The driver depends on `NETDEVICES`, `ETHERNET`, `INET`, `PCI`, `INTEL_IOMMU`, and `INFINIBAND_USER_ACCESS`. These dependencies match the source code’s reliance on netdev notifications, IPv4 address tracking, PCI VFs, IOMMU domains, and uverbs.

## Integration Points
The symbol feeds the usNIC `Makefile` through `obj-$(CONFIG_INFINIBAND_USNIC)`. Selecting ENIC also connects the usNIC verbs driver to Cisco enic firmware command support used by forwarding code.

## Risks
The strict `INTEL_IOMMU` dependency means the driver is not offered on systems without that config path, matching runtime checks in probe. If dependencies are incomplete, compile failures would occur in forwarding, UIOM, or uverbs integration.

## Test/Build Signals
Expected build signals are that `CONFIG_INFINIBAND_USNIC=m` produces `usnic_verbs.ko`, and disabling any required dependency hides or disables this driver option.
