# Research: sources/linux/drivers/pci/pci-bridge-emul.c

## Purpose

This file implements an in-memory PCI bridge and optional PCIe capability configuration-space emulator. It helps PCI host controller drivers expose a fake root port when hardware lacks a real bridge function.

## Important APIs/Data Structures

- `struct pci_bridge_reg_behavior` classifies register bits as read-only, read-write, or write-one-to-clear.
- `pci_regs_behavior` and `pcie_cap_regs_behavior` define standard behavior masks for bridge and PCIe capability registers.
- `pci_bridge_emul_init()` initializes header defaults, capability chains, behavior tables, and feature restrictions.
- `pci_bridge_emul_conf_read()` reads base, SSID, PCIe capability, or extended config regions with callback override support.
- `pci_bridge_emul_conf_write()` applies size masks, RW/W1C behavior, updates in-memory state, and notifies callbacks.

## Control Flow

Initialization sets bridge class, header type, cache line size, capability-list status, and allocates per-instance behavior tables. It chooses SSID and PCIe capability offsets when not preconfigured, builds the capability chain, and adjusts behavior masks for PCIe semantics or disabled prefetchable-memory/I/O forwarding.

Reads locate the target region from the config offset, call the relevant callback if provided, fall back to in-memory data if not handled, mask out reserved bits, and extract byte/word/dword values. Writes first read the old dword, compute a write mask from access size, apply RW and W1C rules, store updated config-space state, translate W1C bits for callback visibility, and call the relevant write callback.

## Dependencies

The file depends on PCI register definitions, endian helpers, memory allocation, and the API/types from `pci-bridge-emul.h`.

## Integration Points

PCI controller drivers route config accesses for fake bridges through this file. Generic PCI enumeration sees a conventional bridge header and optional PCIe root-port capability, while hardware-specific drivers can intercept selected reads/writes.

## Risks

Reserved-bit masking and W1C handling must match PCI/PCIe expectations or generic PCI code may misconfigure windows or fail capability probing. Capability placement logic must avoid overlapping SSID and PCIe capabilities. Callbacks see dword-aligned register numbers after region adjustment, so driver-side offset mistakes can desynchronize hardware and emulated state.

## Test/Build Signals

- Build signal: exported GPL symbols link into PCI controller drivers.
- Enumeration signal: fake bridge config reads return valid vendor/device/class/header/capability data.
- Behavior signal: writes affect only RW bits, clear W1C bits, and leave reserved bits reading zero.
- Feature signal: no-I/O and no-prefetch flags make the corresponding windows read-only/disabled.
