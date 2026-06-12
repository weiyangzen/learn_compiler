# Research: sources/linux/drivers/gpu/drm/ast/ast_drv.c

## Purpose
`ast_drv.c` implements the core AST PCI DRM driver: module parameters, DRM driver registration data, PCI probing, chip detection, MMIO enablement, and suspend/resume/shutdown glue.

## Important APIs/Data Structures
- `ast_modeset` is the module parameter controlling modesetting enablement.
- `ast_driver` uses atomic modeset, GEM, shmem GEM, and fbdev shmem helper operations.
- `ast_pciidlist` matches ASPEED display-class PCI devices with AST2000/AST2100 IDs.
- `ast_detect_chip()` returns chip generation and configuration mode from device-tree, P2A bridge access, PCI revision, SCU revision, and VGA scratch state.

## Control Flow
Probe removes conflicting apertures, enables PCI, maps register BARs, selects I/O register access, requests POST if VGA is disabled, unlocks extended registers, enables MMIO, detects the chip, dispatches to the matching generation-specific `ast_*_device_create()`, registers DRM, and starts clients. Remove and shutdown unregister or atomically shut down KMS. PM paths suspend mode config, save PCI state, restore hardware, and resume display state.

## Dependencies
It depends on PCI, aperture removal, DRM shmem/fbdev helpers, atomic helpers, OF properties for optional SCU revision, and generation-specific create functions declared in `ast_drv.h`.

## Integration Points
This is the root that selects `ast_2000.c` through `ast_2600.c` and hands them mapped MMIO plus `need_post`. It also manages the shared `struct ast_device` initialization helper.

## Risks
Chip/config detection is hardware-state-sensitive and can touch P2A registers only when safe. BAR length checks and MMIO/I/O fallback choices must remain conservative. Resume depends on re-POSTing and restoring mode state correctly.

## Test/Build Signals
Build `ast.o`, boot/probe on several PCI revisions, test VGA-disabled POST entry, device-tree SCU revision path, suspend/resume, shutdown, and DRM client startup.
