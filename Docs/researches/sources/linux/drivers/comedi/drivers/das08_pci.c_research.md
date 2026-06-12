# Research: sources/linux/drivers/comedi/drivers/das08_pci.c

## Purpose
`das08_pci.c` is the PCI bus wrapper for the DAS08 family. It converts PCI enumeration into the board metadata and I/O base expected by the shared DAS08 implementation.

## Important APIs/Data Structures
- `das08_pci_boards[]`: metadata for the `"pci-das08"` variant.
- `das08_pci_auto_attach()`: Comedi auto-attach hook for a PCI device.
- `das08_pci_comedi_driver`: `struct comedi_driver` using `auto_attach`.
- `das08_pci_driver`: Linux `struct pci_driver`.
- `das08_pci_table[]`: PCI ID table mapping vendor/device IDs to this driver.

## Control Flow
- PCI core matches `das08_pci_table` and calls `das08_pci_probe()`.
- `das08_pci_probe()` delegates to `comedi_pci_auto_config()`, which triggers `das08_pci_auto_attach()`.
- `das08_pci_auto_attach()` allocates private state, sets `dev->board_ptr`, enables PCI resources, takes BAR 2 as the I/O base, and calls `das08_common_attach()`.
- Removal is handled through `comedi_pci_auto_unconfig()` and `comedi_pci_detach()`.

## Dependencies
- `comedi_pci.h` for Comedi/PCI glue.
- `das08.h` and the shared attach/runtime code from `das08.c`.
- Linux PCI subsystem for ID matching and BAR management.

## Integration Points
- The only board-specific data fed into the common layer is the single `das08_board_struct` entry.
- `pci_resource_start(pdev, 2)` is the transport-specific handoff that determines where the common code will perform register I/O.
- The file integrates at both Linux PCI and Comedi auto-config layers.

## Risks
- The board model is hardcoded to one descriptor, so variant differentiation depends entirely on the PCI ID match.
- BAR selection is fixed to resource index 2; if hardware revisions move the register window, attach would silently mis-map the device.
- Like the shared DAS08 code, support remains instruction-oriented rather than asynchronous command-driven.

## Test/Build Signals
- Uses `MODULE_DEVICE_TABLE(pci, ...)` and `module_comedi_pci_driver(...)`, indicating standard PCI hotplug integration.
- Module comment marks status as “works”.
- The file is intentionally thin, which is a good sign that most behavior is centralized in the reused common module.

