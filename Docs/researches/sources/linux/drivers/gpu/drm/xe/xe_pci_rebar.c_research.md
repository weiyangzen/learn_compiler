# Research: sources/linux/drivers/gpu/drm/xe/xe_pci_rebar.c

## Purpose
`xe_pci_rebar.c` attempts to resize the local-memory PCI BAR to either a module-parameter requested size or the maximum supported resizable-BAR size.

## Important APIs/Data Structures
- `xe_pci_rebar_resize()` is the only exported function.
- `resize_bar()` wraps `pci_resize_resource()` and reports success/failure.
- It uses `LMEM_BAR`, `xe_modparam.force_vram_bar_size`, PCI reBAR helpers, root-bus resources, and `PCI_COMMAND_MEMORY`.

## Control Flow
The resize function first reads the current LMEM BAR size and exits when resizing is disabled. If a forced size is requested, it checks that exact size is supported and different from current. Otherwise it chooses the maximum supported size and only grows the BAR. Before resizing, it finds a root memory resource above 4 GiB, disables PCI memory decoding, calls `resize_bar()`, reassigns unassigned bus resources, and restores PCI command state.

## Dependencies
This file depends on Linux PCI resource/reBAR APIs, Xe BAR constants, module parameters, device types, and Xe logging macros.

## Integration Points
- `xe_pci_probe()` calls `xe_pci_rebar_resize()` after early device-info setup and before the rest of device probing.
- BAR sizing affects VRAM aperture visibility and later VRAM/TTM setup.
- User-visible diagnostics are emitted with `xe_info()`.

## Risks
- Platform firmware or root bridge resource layout may prevent resizing even when the device advertises reBAR sizes.
- Forced sizes are module-parameter driven; unsupported requests leave the default BAR unchanged.
- Incorrect PCI command restore or resource reassignment would break MMIO/VRAM access, so sequencing is sensitive.

## Test/Build Signals
- Build verifies use of PCI reBAR APIs and Xe BAR constants.
- Probe logs show attempted and final sizes or clear failure messages.
- Functional validation is device probe with VRAM access after resizing and user checks of BAR size through PCI resource files.
