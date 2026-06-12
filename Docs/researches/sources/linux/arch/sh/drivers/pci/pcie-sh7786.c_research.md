# Research: sources/linux/arch/sh/drivers/pci/pcie-sh7786.c

## Purpose
PCIe host-controller support for SH7786 in `sources/linux/arch/sh/drivers/pci/pcie-sh7786.c`. It handles register definitions and controller bring-up for the PCI Express block.

## Important APIs/Data Structures
- Functions or entry points: `sh7786_pci_fixup`, `pci_dev_for_each_resource`, `phy_wait_for_ack`, `pci_wait_for_irq`, `phy_write_reg`, `pcie_clk_init`, `phy_init`, `pcie_reset`, ....
- Data structures: `sh7786_pcie_port`, `sh7786_pcie_hwops`, `resource`, `pci_channel`, `clk`.
- Key macros or constants: `pr_fmt(fmt)`, `DEFINE_CONTROLLER(start, idx)`.

## Control Flow
Initialization is anchored by initcall hooks such as `sh7786_pcie_init`. Within the file, the main callable steps revolve around `sh7786_pci_fixup`, `pci_dev_for_each_resource`, `phy_wait_for_ack`, `pci_wait_for_irq`, `phy_write_reg`, `pcie_clk_init`, ..., with early setup registering devices, IRQ paths, or helper tables before generic subsystems probe.

## Dependencies
- Included headers: `<linux/pci.h>`, `<linux/init.h>`, `<linux/kernel.h>`, `<linux/io.h>`, `<linux/async.h>`, `<linux/delay.h>`, `<linux/dma-map-ops.h>`, `<linux/slab.h>`, ....
- Observed subsystem dependencies: `IRQ core APIs`, `DMA subsystem types`, `PCI core structures`, `platform-device registration`.

## Integration Points
- Forms part of the SH PCI stack: host-controller drivers, access ops, generic scan logic, and board fixups must match each other's expectations.
- Call-level integration is visible through symbols such as `sh7786_pci_fixup`, `pci_dev_for_each_resource`, `phy_wait_for_ack`, `pci_wait_for_irq`, `phy_write_reg`, ....

## Risks
- IRQ setup bugs tend to manifest as lost interrupts, interrupt storms, or wakeup failures, and they are hard to isolate once the wrong mapping is installed.
- DMA paths are concurrency-sensitive: stale residue tracking, ownership bugs, or bad address programming can corrupt memory outside the requesting device.
- PCI controller mistakes can mis-size resources, corrupt config-space access, or route interrupts incorrectly across all downstream devices.

## Test/Build Signals
- Initcall presence (`sh7786_pcie_init`) means boot logs and successful subsystem registration are the first runtime checks.
- The source emits `printk`/`pr_*` diagnostics, so boot logs can confirm whether its setup path ran and whether controller state looked sane.
