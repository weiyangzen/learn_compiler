# Research: sources/linux/drivers/net/ethernet/intel/igbvf/Makefile

## Purpose
This Makefile declares the build target for the Intel 82576/I350 virtual-function Ethernet driver. It connects `CONFIG_IGBVF` to the `igbvf.o` kernel module/object and lists the source objects that compose the driver.

## Important APIs/Data Structures
The important build symbols are `obj-$(CONFIG_IGBVF)` and `igbvf-y`. The object list is `vf.o`, `mbx.o`, `ethtool.o`, and `netdev.o`, which together provide hardware operation tables, PF/VF mailbox communication, ethtool operations, and the PCI/netdev runtime.

## Control Flow
There is no runtime control flow in this file. During kernel build, Kbuild includes `igbvf.o` only when `CONFIG_IGBVF` is enabled. The `igbvf-y` assignment tells Kbuild to link the four listed object files into that driver object.

## Dependencies
This file depends on Kbuild conventions and the configuration symbol `CONFIG_IGBVF`. Its listed source files must provide all symbols referenced inside the `igbvf` driver subset, including `igbvf_driver_name`, module init/exit, mailbox initialization, and hardware operation setup.

## Integration Points
The file is consumed by the Linux kernel build system through the parent directory's Kbuild recursion. It integrates the VF driver with module selection and with compilation of the Intel Ethernet driver subtree.

## Risks
Adding a source file to the driver without updating `igbvf-y` would cause link failures or missing behavior. Removing or reordering entries is usually low risk, but omitting `netdev.o` would remove module registration, omitting `vf.o` or `mbx.o` would break hardware initialization, and omitting `ethtool.o` would leave `igbvf_set_ethtool_ops` unresolved.

## Test/Build Signals
The direct signal is a kernel build with `CONFIG_IGBVF=m` or `CONFIG_IGBVF=y`. Successful output should compile the four constituent objects and link `igbvf.o` without unresolved symbols.
