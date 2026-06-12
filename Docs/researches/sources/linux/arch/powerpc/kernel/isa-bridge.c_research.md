# Research: sources/linux/arch/powerpc/kernel/isa-bridge.c

## Purpose
This file tracks the presence and mapping of a legacy ISA bridge on PowerPC systems. It discovers ISA bridges from device tree and PCI events, maps ISA I/O space, and maintains global references used by code that depends on ISA-style port access.

## Important APIs/data structures
- Global state: `isa_io_base`, `isa_bridge_devnode`, `isa_bridge_pcidev`.
- Discovery helpers: `isa_bridge_find_early`, `isa_bridge_init_non_pci`, `isa_bridge_find_late`.
- Mapping/parsing helpers: `remap_isa_base`, `process_ISA_OF_ranges`.
- Removal and notifier hooks: `isa_bridge_remove`, `isa_bridge_notify`, `isa_bridge_notifier`, `isa_bridge_init`.
- Constants: `ISA_SPACE_MASK`, `ISA_SPACE_IO`.

## Control flow
- Early discovery paths scan OF nodes of type `isa`, locate the node associated with a host bridge, parse its `ranges`, and map up to 64K of ISA I/O space into the fixed ISA virtual window.
- `process_ISA_OF_ranges` validates range type, alignment, and size, selects a physical base, and calls `remap_isa_base`; it also has a fallback path that maps 64K if a parent PHB base exists but OF ranges are unusable.
- Late PCI discovery is handled through a bus notifier. On device add, the notifier either associates a PCI device with an already-known early ISA node or discovers a new ISA PCI device and maps it. On delete, it tears the mapping down if the tracked bridge disappears.
- `isa_bridge_remove` clears global references and unmaps the fixed ISA virtual window.

## Dependencies
- Device-tree range parsing and PCI infrastructure.
- I/O mapping helpers like `vmap_page_range`, `early_ioremap_range`, and `vunmap_range`.
- PowerPC PCI/ISA bridge headers.

## Integration points
- Supplies the global ISA I/O base used by port I/O helpers and ISA-aware code.
- Coordinates early firmware/device-tree discovery with later PCI bus enumeration.
- Exports `isa_bridge_pcidev` for GPL consumers.

## Risks
- The file manages a single global ISA bridge view; unusual multi-bridge systems or hot-remove behavior may not fit well.
- Unmapping comments note that drivers do not fully handle bridge removal, so runtime remove remains risky.
- Correctness depends on device-tree `ranges` accuracy and fixed ISA virtual-window conventions.

## Test/build signals
- Runtime validation is successful ISA port access on systems with early or late-discovered ISA bridges.
- PCI bus notifier behavior is important for hot-add/remove or delayed probe scenarios.
- No self-tests are present.
