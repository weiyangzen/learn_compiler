# Research: sources/linux/drivers/pci/switch/Kconfig

## Purpose
This Kconfig fragment defines the PCI switch controller driver menu and the `PCI_SW_SWITCHTEC` option for Microsemi Switchtec PCIe switch management support.

## Important APIs and Data Structures
- `menu "PCI switch controller drivers"` scopes switch-controller options and depends on `PCI`.
- `config PCI_SW_SWITCHTEC` is a tristate option that enables the Switchtec management driver.
- The help text documents userspace MRPC submission through `/dev/switchtecX` and points to `Documentation/driver-api/switchtec.rst`.

## Control Flow
There is no runtime control flow. During configuration, the menu is visible only when PCI is enabled, and selecting or building `PCI_SW_SWITCHTEC` controls whether `switchtec.o` is compiled by the sibling Makefile.

## Dependencies
The menu depends on global `CONFIG_PCI`. The option itself is consumed by `sources/linux/drivers/pci/switch/Makefile`.

## Integration Points
Kernel configuration tools expose this menu entry. The selected symbol gates compilation of `switchtec.c` and therefore the Switchtec PCI driver, class device, char-device ABI, and sysfs attributes.

## Risks
The option text names MicroSemi/Microsemi and the driver ABI; stale help text can mislead userspace expectations. Missing dependencies here would show the option in builds that cannot compile the driver, but the current fragment keeps it under `depends on PCI`.

## Test/Build Signals
Configuration signal is the presence of `CONFIG_PCI_SW_SWITCHTEC=y` or `m` in `.config`. Build signal is `switchtec.o` compiled when the symbol is enabled and omitted otherwise.
