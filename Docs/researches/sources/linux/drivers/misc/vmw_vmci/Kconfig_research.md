# Research: sources/linux/drivers/misc/vmw_vmci/Kconfig

## Purpose
This Kconfig file defines the VMware VMCI driver option. VMCI is VMware's Virtual Machine Communication Interface for high-speed host/guest and guest/guest communication through a virtual PCI device.

## Important APIs/Data Structures
The option is `config VMWARE_VMCI`, a tristate titled `"VMware VMCI Driver"`. It depends on `(X86 || ARM64) && !CPU_BIG_ENDIAN && PCI`. The help text states that the module name is `vmw_vmci`.

## Control Flow
There is no runtime control flow in this file. At configuration time, enabling the symbol lets the directory Makefile build the multi-object `vmw_vmci` driver.

## Dependencies
The explicit dependencies select little-endian x86 or arm64 systems with PCI. Those match the VMCI device model and exclude big-endian CPUs.

## Integration Points
The symbol drives `sources/linux/drivers/misc/vmw_vmci/Makefile`. Other VMware drivers, such as the balloon driver in this work item, can use VMCI APIs when the driver is available.

## Risks
VMCI is only useful on VMware virtual platforms with the matching virtual PCI device. Enabling it on unsupported platforms should compile but not bind at runtime. Dependency changes must remain aligned with the object code's architecture and PCI assumptions.

## Test/Build Signals
Configuration tests should verify visibility only on x86 or arm64 little-endian PCI builds, and module naming as `vmw_vmci` for `=m`. Runtime validation belongs to the VMCI source objects listed in the Makefile.
