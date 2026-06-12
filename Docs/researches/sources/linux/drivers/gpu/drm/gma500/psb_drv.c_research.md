# Research: sources/linux/drivers/gpu/drm/gma500/psb_drv.c

## Purpose
Implements the GMA500 PCI DRM driver entry point, device matching, probe/remove, driver load/unload, MMIO mapping, GTT/GEM/MMU setup, IRQ/vblank setup, modeset setup, backlight registration, and module registration.

## Important APIs/Data Structures
Key objects are the PCI ID table, `drm_driver driver`, `pci_driver psb_pci_driver`, and runtime PM ops. Main functions are `psb_pci_probe()`, `psb_driver_load()`, `psb_driver_unload()`, `psb_do_init()`, `psb_spank()`, `gma_remove_conflicting_framebuffers()`, and module init/exit.

## Control Flow
Probe removes conflicting framebuffers, enables PCI, allocates `drm_psb_private`, stores drvdata, loads device state based on chip ops from PCI ID data, registers DRM, and starts DRM clients. Load maps VDC/SGX/AUX MMIO, discovers LPC GPIO on MRST, sets up OpRegion and chip ops, initializes power, scratch page, GTT, GEM, SGX MMU, stolen-memory mappings, IRQs, modeset, polling, and backlight. Unload unwinds backlight, modeset, IRQs, chip teardown, OpRegion, MMU, GEM/GTT, scratch page, mappings, PCI references, BIOS, and power.

## Dependencies
Depends on DRM core/client/GEM helpers, PCI, aperture helpers, ACPI video, GTT/GEM/MMU files, IRQ handling, chip ops, and display helpers.

## Integration Points
This is the top-level integration file for all listed GMA500 subsystems.

## Risks
Some return paths after `psb_do_init()` and backlight init return directly instead of jumping to full unwind. `psb_mmu_insert_pfn_sequence()` return is not checked before binding contexts. AUX fallback may alias `aux_reg` to `vdc_reg`, while unload only unmaps `aux_reg` if non-NULL, risking double-unmap semantics if not handled elsewhere.

## Test/Build Signals
Build signals are module compile/link and PCI ID table registration. Runtime signals are probe success, DRM device registration, connector enumeration, vblank/IRQ operation, and clean remove/unload.
