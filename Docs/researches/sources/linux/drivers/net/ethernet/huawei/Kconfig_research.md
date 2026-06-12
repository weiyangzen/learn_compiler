# Research: sources/linux/drivers/net/ethernet/huawei/Kconfig

## Purpose
`huawei/Kconfig` defines the top-level kernel configuration menu switch for Huawei Ethernet drivers. It gates the visibility of child HiNIC and HiNIC3 driver options.

## Important APIs/data structures
The key symbol is `NET_VENDOR_HUAWEI`, a boolean menu option named "Huawei devices" with default `y`. The file sources `drivers/net/ethernet/huawei/hinic/Kconfig` and `drivers/net/ethernet/huawei/hinic3/Kconfig` only inside the `if NET_VENDOR_HUAWEI` block.

## Control flow
Kconfig evaluation first exposes the vendor selector. If it is enabled, the HiNIC and HiNIC3 child Kconfig files are parsed and their driver symbols become configurable. If disabled, those child questions are skipped without directly changing kernel code outside the selected symbols.

## Dependencies
This file depends on the kernel Kconfig language and the relative driver Kconfig paths. It has no C-level dependencies.

## Integration points
The symbol is consumed by the networking driver configuration hierarchy. The sourced child Kconfigs connect this vendor menu to actual build symbols such as `CONFIG_HINIC` and `CONFIG_HINIC3`, which are later used by Makefiles.

## Risks
Incorrect source paths would hide child drivers from configuration. Changing the default or gating behavior can affect discoverability of Huawei NIC drivers in menuconfig. This file does not select driver dependencies itself; child Kconfigs must declare those.

## Test/build signals
Kconfig parsing should show "Huawei devices" under Ethernet vendors. With it enabled, HiNIC and HiNIC3 options should appear. Generated `.config` values then drive the Huawei Makefile entries.
