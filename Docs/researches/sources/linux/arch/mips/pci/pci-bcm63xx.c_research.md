# Research: sources/linux/arch/mips/pci/pci-bcm63xx.c

## Purpose
This file brings up the Broadcom BCM63xx PCI or PCIe host bridge on MIPS systems. It defines the host controller resources, performs low-level bridge and window programming, optionally supports a fake CardBus bridge, and registers the resulting `pci_controller` instances with the generic MIPS PCI layer.

## Important APIs/data structures
- `struct resource bcm_pci_mem_resource`, `bcm_pci_io_resource`, `bcm_pcie_mem_resource`: describe CPU-visible PCI/PCIe address windows.
- `struct pci_controller bcm63xx_controller`, `bcm63xx_cb_controller`, `bcm63xx_pcie_controller`: hand platform ops/resources to generic PCI code.
- `bcm63xx_int_cfg_readl()` / `bcm63xx_int_cfg_writel()`: internal config-space accessors through MPI config address/data registers.
- `bcm63xx_register_pcie()` and `bcm63xx_register_pci()`: main initialization paths for PCIe-capable and legacy PCI-capable SoCs.
- Global `bcm63xx_pci_enabled`: runtime gate used to disable bus bring-up.

## Control flow
`bcm63xx_pci_init()` runs at `arch_initcall` time, aborts if `bcm63xx_pci_enabled` is false, and dispatches by CPU ID. PCIe-capable parts call `bcm63xx_register_pcie()`, which enables the PCIe clock, resets the SERDES/core, configures bridge options, masks interrupts, sets class/BAR behavior, and registers the PCIe controller. Legacy PCI parts call `bcm63xx_register_pci()`, which remaps config I/O, programs local-to-PCI memory and I/O windows, configures CardBus routing, enables GPIO and bus-master windows, adjusts retry/prefetch/endian settings, enables interrupts, registers one or two controllers, and reserves the I/O mapping region.

## Dependencies
- Broadcom SoC helpers from `<bcm63xx_*>` headers and reset/clock APIs.
- External PCI ops declared in `pci-bcm63xx.h` and implemented elsewhere.
- Generic Linux PCI registration via `register_pci_controller()`.
- Optional `CONFIG_CARDBUS` branches alter resources and registration.

## Integration points
- Hands `bcm63xx_*_controller` objects to the generic MIPS PCI core in `arch/mips/pci/pci.c`.
- Relies on board/NVRAM code to set `bcm63xx_pci_enabled`.
- Shares symbols with `ops-bcm63xx.c` through `bcm63xx_pci_ops`, `bcm63xx_cb_ops`, and `bcm63xx_pcie_ops`.
- CardBus window assumptions are meant to be adjusted later by PCI fixup logic.

## Risks
- The file explicitly notes SMP-unsafety around config cycles because CPU I/O accesses and config remapping share the same small window without broad locking.
- SoC-specific register sequences are fragile; a wrong CPU ID path would misprogram bridge hardware.
- PCIe initialization assumes clock acquisition and SERDES reset complete successfully; failure handling is thin after `clk_prepare_enable()`.
- Legacy PCI bus-master window sizing depends on reported RAM size and contains a special warning path for early BCM6348 revisions with a 16 MB limit.

## Test/build signals
- Compiles only when BCM63xx PCI support is selected indirectly by platform configuration.
- Successful runtime bring-up should result in registered PCI host buses and, for the legacy path, a reserved I/O region named `"bcm63xx PCI IO space"`.
- The `printk` warning for BCM6348 memory size and resource registration behavior are useful runtime signals when validating platform-specific paths.
