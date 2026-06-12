# Research: sources/linux/arch/arm/mach-orion5x/common.h

## Purpose
Public interface for Orion5x SoC support. It exports init helpers, PCI hooks, MBUS attribute constants, optional board hooks, and register bit helpers shared by board files and sibling drivers.

## Important APIs/Data Structures
Notable callable symbols: `orion5x_map_io`, `orion5x_init_early`, `orion5x_init_irq`, `orion5x_init`, `orion5x_id`, `clk_init`, `orion5x_timer_init`, `orion5x_setup_wins`.
Notable structs/types: `mv643xx_eth_platform_data`, `mv_sata_platform_data`, `pci_bus`, `pci_host_bridge`, `pci_sys_data`, `pci_dev`, `tag`.
Notable constants/macros: `__ARCH_ORION5X_COMMON_H`, `ORION_MBUS_PCIE_MEM_TARGET`, `ORION_MBUS_PCIE_MEM_ATTR`, `ORION_MBUS_PCIE_IO_TARGET`, `ORION_MBUS_PCIE_IO_ATTR`, `ORION_MBUS_PCIE_WA_TARGET`, `ORION_MBUS_PCIE_WA_ATTR`, `ORION_MBUS_PCI_MEM_TARGET`.

## Control Flow
This header has no direct runtime path. Its control impact comes from the declarations and constants it exports to sibling C/assembly files, so drift between this contract and its consumers would surface at compile time or as low-level hardware misconfiguration.

## Dependencies
Direct include dependencies: `linux/reboot.h`. These headers show the main coupling points for this file: Linux core facilities, SoC register descriptions, and sibling machine-layer APIs.

## Integration Points
Consumers are sibling machine files that include this header for constants, prototypes, or exported static-data declarations. Most visible integration points are `orion5x_init`, `orion5x_pci_sys_setup`, `orion5x_pci_sys_scan_bus`, `orion5x_eth_init`, `orion5x_sata_init`, `orion5x_uart0_init`, `orion5x_ehci0_init`.

## Risks
Touches raw mmio registers directly, so wrong offsets or sequencing cause hard-to-debug boot/runtime failures.

## Test/Build Signals
## Test/build signals
heavily boot-path oriented (`__init`); contains explicit compile-time feature guards; compile validation mainly comes from inclusion by sibling sources rather than dedicated tests.
