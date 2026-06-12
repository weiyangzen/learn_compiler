# Research: sources/linux/drivers/pci/access.c

## Purpose
`access.c` implements PCI configuration-space access helpers. It serializes raw bus config reads/writes, provides generic MMIO config accessors, blocks userspace config access during unsafe periods, wraps PCIe Capability access with implemented-register checks, and exports device-level read/write helpers.

## Important APIs and Data Structures
- `pci_lock` is the global raw spinlock protecting config-space access unless `CONFIG_PCI_LOCKLESS_CONFIG` disables locking for bus operations.
- Macro-generated `pci_bus_read_config_*()` and `pci_bus_write_config_*()` functions validate alignment, call `bus->ops`, and export byte/word/dword access.
- Generic helpers `pci_generic_config_read()`, `pci_generic_config_write()`, `pci_generic_config_read32()`, and `pci_generic_config_write32()` use `bus->ops->map_bus()`.
- `pci_cfg_access_lock()`, `pci_cfg_access_trylock()`, and `pci_cfg_access_unlock()` manipulate `dev->block_cfg_access` and `pci_cfg_wait`.
- PCIe helpers include `pcie_capability_read_*()`, `pcie_capability_write_*()`, and clear/set variants.
- Device wrappers `pci_read_config_*()` and `pci_write_config_*()` add disconnected-device handling.

## Control Flow
Bus-level config access validates position alignment, locks, invokes the host-controller `read` or `write` method, sets error responses on failed reads, and unlocks. User-facing config access takes `pci_lock`, sleeps on `pci_cfg_wait` if `block_cfg_access` is set, performs the operation, then converts PCIBIOS errors to errno. Generic config operations map a bus/devfn/offset to an MMIO address and perform sized reads/writes; the 32-bit-only write helper warns once when sub-dword read-modify-write may corrupt RW1C bits. PCIe capability reads first verify the capability and register are implemented for the function type and capability version; unimplemented registers read as zero except downstream-port slot status presence detect.

## Dependencies
The file depends on `struct pci_bus` operations, `struct pci_dev` state fields, PCIe type/capability helpers from internal `pci.h`, Linux wait queues, raw spinlocks, module exports, and resource/config constants from PCI headers.

## Integration Points
Nearly all PCI core and driver config-space operations route through these helpers. Host bridge and controller drivers provide `pci_ops` callbacks consumed here. `ats.c` and many feature files use `pci_read_config_*()` and `pci_write_config_*()`. Sysfs/proc userspace config access uses the user helpers and lockout mechanism.

## Risks
Config access locking is global and interrupt-safe; misuse can deadlock if callers sleep while holding incompatible locks. `CONFIG_PCI_LOCKLESS_CONFIG` changes serialization assumptions. The 32-bit-only generic write path may corrupt adjacent RW1C bits, acknowledged by a warning. PCIe implemented-register filtering must track spec rules, or callers may write nonexistent registers or miss valid ones. Blocking config access must always be unlocked to avoid indefinitely sleeping userspace operations.

## Test and Build Signals
Tests should cover aligned and misaligned byte/word/dword access, disconnected devices, blocked config access wakeup, generic ECAM read/write paths, 32-bit-only sub-dword warning behavior, and PCIe capability access across endpoint, bridge, root port, downstream port, and non-PCIe devices. Build signals include `CONFIG_PCI_LOCKLESS_CONFIG` on/off.
