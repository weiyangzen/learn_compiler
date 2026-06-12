# Research: sources/linux/drivers/infiniband/hw/vmw_pvrdma/Kconfig

## Purpose
This Kconfig entry makes the VMware Paravirtualized RDMA driver selectable in kernel configuration. It describes the driver as low-level support for VMware's PVRDMA adapter and notes its interaction with VMXNET3 for Ethernet capabilities.

## Important APIs/Data Structures
The key symbol is `CONFIG_INFINIBAND_VMWARE_PVRDMA`, declared as a tristate. Its dependencies are `NETDEVICES`, `ETHERNET`, `PCI`, `INET`, and `VMXNET3`.

## Control Flow
There is no runtime control flow. At configuration time, the symbol can be disabled, built into the kernel, or built as a module when dependencies are satisfied.

## Dependencies
The dependency list mirrors the implementation: PCI for the PVRDMA function, networking/Ethernet/INET for RoCE behavior and netdevice integration, and VMXNET3 for the paired Ethernet device expected by probe.

## Integration Points
The symbol controls the `obj-*` rule in the PVRDMA Makefile and makes the module visible in the InfiniBand hardware driver menu.

## Risks
If VMXNET3 is unavailable, the driver cannot be configured even if the PVRDMA PCI function exists. Missing dependency updates can cause unresolved symbols or hidden runtime assumptions when networking or RDMA core APIs change.

## Test/Build Signals
Configuration tests should confirm the symbol appears only when dependencies are enabled. Build signals are `vmw_pvrdma.o` being compiled for `=y` or `=m` and omitted for `=n`.
