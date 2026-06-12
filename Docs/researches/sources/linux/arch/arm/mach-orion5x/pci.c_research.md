# Research: sources/linux/arch/arm/mach-orion5x/pci.c

## Purpose
Implements Orion5x PCIe and legacy PCI host-controller support. It handles config-space access, MBUS/DDR window setup, local bus-number programming, resource registration, a PCIe config-read workaround, and root-complex class fixups.

## Important APIs/Data Structures
Notable callable symbols: `orion5x_pcie_id`, `pcie_valid_config`, `DEFINE_SPINLOCK`, `spin_lock_irqsave`, `orion_pcie_rd_conf`, `spin_unlock_irqrestore`, `orion_pcie_wr_conf`, `pcie_setup`.
Notable structs/types: `pci_bus`, `pci_ops`, `pci_sys_data`, `resource`, `mbus_dram_target_info`, `mbus_dram_window`, `pci_dev`, `pci_host_bridge`.
Notable constants/macros: `PCIE_BASE`, `ORION5X_PCI_REG`, `PCI_MODE`, `PCI_CMD`, `PCI_P2P_CONF`, `PCI_CONF_ADDR`, `PCI_CONF_DATA`, `PCI_MODE_64BIT`.

## Control Flow
PCI enumeration begins via `orion5x_pci_sys_setup()`/`orion5x_pci_sys_scan_bus()`, which dispatch bus 0 to PCIe and bus 1 to legacy PCI. The PCIe path runs `pcie_setup()` and optionally swaps in the workaround read method; the PCI path programs bus numbers, DRAM BAR windows, command ordering, and resources through `pci_setup()`. Root-complex fixup runs through `rc_pci_fixup()` before generic PCI core probing continues.

## Dependencies
Direct include dependencies: `linux/kernel.h`, `linux/pci.h`, `linux/slab.h`, `linux/mbus.h`, `video/vga.h`, `asm/irq.h`, `asm/mach/pci.h`, `plat/pcie.h`. These headers show the main coupling points for this file: Linux core facilities, SoC register descriptions, and sibling machine-layer APIs.

## Integration Points
This file integrates with the surrounding machine layer through the registration or helper symbols it calls/exports. Most visible integration points are `orion5x_pci_sys_setup`, `orion5x_pci_sys_scan_bus`, `mvebu_mbus_add_window_by_id`.

## Risks
Touches raw mmio registers directly, so wrong offsets or sequencing cause hard-to-debug boot/runtime failures; host-controller setup contains soc-specific workarounds and bus-number/resource programming that can fail in non-obvious ways when the boot environment or topology changes.

## Test/Build Signals
## Test/build signals
heavily boot-path oriented (`__init`).
