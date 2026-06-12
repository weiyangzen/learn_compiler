# Research: sources/linux/drivers/net/ethernet/huawei/hinic/Kconfig

## Purpose
`hinic/Kconfig` defines the build configuration symbol for the Huawei Intelligent PCIe Network Interface Card driver.

## Important APIs/data structures
The main symbol is `HINIC`, a tristate option named "Huawei Intelligent PCIE Network Interface Card". It depends on `PCI_MSI` and either `X86` or `ARM64`, and it selects `NET_DEVLINK`.

## Control flow
When the Huawei vendor menu is enabled and architecture/dependency constraints are met, users can choose `HINIC` as built-in, module, or disabled. Selecting it enables devlink support and causes the HiNIC Makefile to build the driver object list.

## Dependencies
The driver configuration requires PCI MSI interrupt support and an x86 or arm64 target. `NET_DEVLINK` is selected because the driver implements devlink flash update and health reporters in `hinic_devlink.c`.

## Integration points
`CONFIG_HINIC` is consumed by `huawei/Makefile` and `huawei/hinic/Makefile`. It controls compilation of core HiNIC TX/RX, hardware, management, ethtool, devlink, SR-IOV, and debugfs files.

## Risks
Adding features with new dependencies requires updating this Kconfig or compilation can fail on unsupported configurations. Selecting `NET_DEVLINK` makes devlink part of the driver surface whenever HiNIC is enabled.

## Test/build signals
Kconfig should offer `HINIC` only when `PCI_MSI` and architecture constraints are satisfied. Enabling it should produce a build of `hinic.o` and include devlink support.
