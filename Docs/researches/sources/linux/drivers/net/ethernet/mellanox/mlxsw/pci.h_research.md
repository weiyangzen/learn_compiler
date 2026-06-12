# Research: sources/linux/drivers/net/ethernet/mellanox/mlxsw/pci.h

## Purpose
`pci.h` declares Mellanox Spectrum PCI device IDs and the registration shim for the `mlxsw` PCI transport. It lets chip-specific drivers reuse common PCI probe/remove/reset handling.

## Important APIs/Data Structures
- Device ID constants cover Spectrum, Spectrum-2, Spectrum-3, and Spectrum-4.
- `mlxsw_pci_driver_register(struct pci_driver *pci_driver)` registers a PCI driver with common `mlxsw` transport callbacks when `CONFIG_MLXSW_PCI` is enabled.
- `mlxsw_pci_driver_unregister(struct pci_driver *pci_driver)` unregisters it.
- Disabled builds provide stubs that return success for register and do nothing for unregister.

## Control Flow
The header uses `IS_ENABLED(CONFIG_MLXSW_PCI)` to select real declarations or stubs. The real implementation in `pci.c` mutates the supplied `pci_driver` by setting probe, remove, shutdown, and error-handler callbacks before registering with the PCI core.

## Dependencies
It includes Linux `pci.h` for `struct pci_driver`. It is consumed by mlxsw PCI-capable upper drivers.

## Integration Points
This header is the public boundary for chip drivers that want PCI transport support without owning BAR mapping, command execution, async queues, or reset handling directly.

## Risks
The disabled stub returning success can make upper-driver module init succeed even when PCI transport support is absent; actual device binding will not occur. Callers should not install their own probe/remove callbacks and expect them to coexist with the common transport wrapper.

## Test/Build Signals
Build with `CONFIG_MLXSW_PCI=y/m` should link exported symbols from `pci.c`. Build without PCI transport should still compile callers using the stubs. Runtime binding should match the defined Spectrum PCI device IDs in upper drivers.
