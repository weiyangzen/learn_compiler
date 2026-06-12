# Research: sources/linux/drivers/bcma/driver_pci_host.c

## Purpose
This file turns a BCMA PCIe core into a PCI host bridge on supported SoCs. It detects hostmode, exposes PCI config-space accessors for downstream devices, programs the bridge windows/resources, enables root-complex features, and installs Linux PCI fixups and IRQ mapping helpers.

## Important APIs/Data Structures
- `bool bcma_core_pci_is_in_hostmode(struct bcma_drv_pci *pc)`: MIPS-specific hostmode detection by probing the core MMIO window.
- `bcma_extpci_read_config` and `bcma_extpci_write_config`: downstream config-space access for device 0 and external slots.
- `bcma_core_pci_hostmode_read_config` / `write_config`: `struct pci_ops` hooks used by the Linux PCI core.
- `void bcma_core_pci_hostmode_init(struct bcma_drv_pci *pc)`: main host-bridge setup path.
- `int bcma_core_pci_plat_dev_init(struct pci_dev *dev)`: platform fixup called during downstream `pci_enable_device()`.
- `int bcma_core_pci_pcibios_map_irq(const struct pci_dev *dev)`: maps downstream devices to the BCMA interrupt.
- `struct bcma_drv_pci_host`: host-controller wrapper holding `pci_controller`, `pci_ops`, resources, and config-space lock.

## Control Flow
- `bcma_core_pci_is_in_hostmode()` first narrows support to specific chip-id prefixes, enables the PCI core, then uses `mips_busprobe32()` to infer whether the core responds as a host bridge.
- `bcma_core_pci_hostmode_init()` allocates `bcma_drv_pci_host`, initializes config-space lock and PCI controller resources, then resets the root complex and programs address windows (`SBTOPCI0/1/2`) differently for BCM4716, BCM4748, BCM4706, and generic cases.
- After the mandatory post-reset delay, it optionally enables CRS visibility via `bcma_core_pci_enable_crs()`, tunes payload/read-request size on some SoCs, enables bridge memory/mastering, unmasks INTA, and registers the controller with `register_pci_controller()`.
- Linux PCI enumeration later comes back through the installed `pci_ops`, which serialize config transactions with `cfgspace_lock` and route requests to `bcma_extpci_*`.
- Early PCI fixups adjust the root bridge BAR behavior and child BAR assignments, while `bcma_core_pci_plat_dev_init()` sets IRQ lines and clamps downstream read-request size to 128 bytes.

## Dependencies
- BCMA private internals from `bcma_private.h`.
- Linux PCI core, MIPS `register_pci_controller`, and `get_dbe`/`mips_busprobe32`.
- SoC-specific address constants such as `BCMA_SOC_PCI_DMA`, `BCMA_SOC_PCI_CFG`, and per-core memory windows.
- `bcma_core_irq()` from the BCMA core layer for IRQ mapping.

## Integration Points
- `driver_pci.c` delegates to `bcma_core_pci_hostmode_init()` when `hostmode` is detected.
- The Linux PCI subsystem consumes the installed `pci_ops`, fixups, and exported helpers for platform device initialization and IRQ mapping.
- Downstream devices behind the BCMA PCIe root complex depend on this file for enumeration, resource assignment, and config-space access.

## Risks
- Hostmode probing is explicitly MIPS-specific; the comments note the registration path is not portable to non-MIPS platforms without changes.
- The code uses large SoC- and core-unit-specific address rules; missing a chip variant can produce broken windows or overlapping resource maps.
- Config access to external devices uses temporary `ioremap()` of calculated config-space addresses and bus exception probing, which is robust but relatively expensive and architecture-coupled.
- A notable snapshot risk is build-time integration elsewhere: this file assumes the broader platform provides the right PCI controller hooks and fixup invocation.

## Test/Build Signals
- Exported symbols: `bcma_core_pci_plat_dev_init` and `bcma_core_pci_pcibios_map_irq`.
- Runtime logs such as `"PCIEcore in host mode found"` and `"PCI: Fixing up..."` are the main operational signals.
- Healthy behavior means downstream enumeration succeeds, BARs are assigned, config reads return valid vendor IDs, and IRQ lines map to `bcma_core_irq()`.
