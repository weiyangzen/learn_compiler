# Research: sources/linux/arch/arm/plat-orion/include/plat/pcie.h

## Purpose
This header defines the low-level Orion PCIe controller API used by platform PCI code. It exposes register-oriented helpers for device identification, link state, bus numbering, controller reset/setup, and config-space access.

## Important APIs/data structures
- Identification and state helpers:
  - `orion_pcie_dev_id`
  - `orion_pcie_rev`
  - `orion_pcie_link_up`
  - `orion_pcie_x4_mode`
- Bus-number management:
  - `orion_pcie_get_local_bus_nr`
  - `orion_pcie_set_local_bus_nr`
- Controller bring-up:
  - `orion_pcie_reset`
  - `orion_pcie_setup`
- Config-space accessors:
  - `orion_pcie_rd_conf`
  - `orion_pcie_rd_conf_tlp`
  - `orion_pcie_rd_conf_wa`
  - `orion_pcie_wr_conf`
- Depends on `struct pci_bus` for config-space transactions.

## Control flow
- The intended bring-up order is visible from the API surface:
  1. identify the controller and link state
  2. optionally reset the block
  3. program local bus numbering
  4. call `orion_pcie_setup`
  5. use the config-space access helpers during PCI enumeration
- Separate read helpers show that callers may choose standard config reads, TLP-header-based reads, or a workaround path backed by a different MMIO base.

## Dependencies
- Depends on PCI core types and MMIO access conventions.
- Implemented by `pcie.c`.
- Includes fit with the address-map layer because controller setup configures DRAM/MBUS decode windows.

## Integration points
- Platform PCI host-controller code uses these declarations to hide register offsets and controller quirks behind a small API.
- The multiple config-read variants expose controller-specific workarounds without forcing callers to duplicate MMIO logic.
- The header is also the interface boundary between generic Orion platform support and variant-specific PCIe host glue.

## Risks
- The API is low-level and register-centric, so callers can easily invoke setup steps out of order.
- Config-space helpers assume the caller provides the correct mapped base and valid `struct pci_bus` context.
- Maintaining three config-read paths increases the chance of subtle divergence in error handling or width extraction.

## Test/build signals
- Successful compilation of `pcie.c` and any platform PCI host glue is the immediate build signal.
- Runtime validation should cover:
  - link-up detection
  - reset behavior
  - local bus number changes
  - 1-, 2-, and 4-byte config transactions through each supported read/write path
