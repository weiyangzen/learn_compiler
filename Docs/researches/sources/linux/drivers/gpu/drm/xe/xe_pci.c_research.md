# Research: sources/linux/drivers/gpu/drm/xe/xe_pci.c

## Purpose
`xe_pci.c` is the PCI driver front door for Xe. It owns device-id matching, static platform descriptors, GMD_ID-based IP discovery, early device-info population, GT/tile allocation, probe/remove/shutdown, system and runtime PCI PM callbacks, and PCI driver registration.

## Important APIs/Data Structures
- `pciidlist` maps Intel PCI IDs to `struct xe_device_desc` descriptors.
- `struct xe_device_desc`, `struct xe_graphics_desc`, `struct xe_media_desc`, and `struct xe_ip` instances describe platform capabilities and engine/IP layouts.
- `xe_pci_probe()` performs the main probe sequence.
- `xe_pci_remove()` tears down the device and disables PF VFs when needed.
- `xe_pci_suspend()`, `xe_pci_resume()`, `xe_pci_runtime_suspend()`, `xe_pci_runtime_resume()`, and `xe_pci_runtime_idle()` bridge PCI PM callbacks to `xe_pm`.
- `xe_pci_to_pf_device()` resolves the PF Xe device for a VF.
- `xe_register_pci_driver()` and `xe_unregister_pci_driver()` register the Linux `pci_driver`.

## Control Flow
Probe validates force-probe policy, defers for display if needed, enables the PCI device, creates `xe_device`, sets master, initializes early static info, optionally resizes reBAR, runs early device probe, handles survivability mode, discovers GMD_ID IP versions, allocates tiles/GTs/VRAM, probes display, initializes PM, probes the full device, and enables PM. Removal disables SR-IOV VFs for PFs, skips normal teardown in boot survivability mode, then removes the device and finalizes PM. Runtime/system PM callbacks save/restore PCI state and delegate actual GPU sequencing to `xe_pm`.

## Dependencies
This file depends on Linux PCI/module/PM APIs, DRM driver/display helpers, Intel PCI ID macros, configfs policy, MMIO, GT/GuC bootstrap, tile/VRAM allocation, reBAR, SR-IOV, PM, survivability mode, platform stepping, and display probing.

## Integration Points
- The `pci_driver` object exports probe, remove, shutdown, SR-IOV, and PM callbacks to the kernel PCI core.
- Static descriptors feed `xe->info`, which is consumed by almost every Xe subsystem.
- GMD_ID discovery feeds graphics/media version selection used by PAT, workarounds, engines, PM, and memory management.
- Runtime/system PM callbacks coordinate with `xe_pm.c` and PCI D3hot/D3cold state.
- `xe_pci_to_pf_device()` supports VF-to-PF lookups for SR-IOV code.

## Risks
- Descriptor mistakes can expose wrong engine masks, memory limits, feature flags, or force-probe policy.
- GMD_ID reads are special for SR-IOV VFs and happen before full GT setup, so bootstrap failures abort probe.
- Probe ordering is tight: PM, display, device early probe, info init, and GT allocation all depend on prior state.
- D3cold toggling touches the root port and must remain aligned with `xe_pm` local-memory eviction decisions.
- Configfs-disabled primary GT is currently fatal.

## Test/Build Signals
- Build coverage catches descriptor type and callback signature drift.
- KUnit static stubs are present for GMD_ID and tile-count probing.
- Probe logs expose platform, graphics/media version, stepping, SR-IOV mode, tile count, and D3cold capability.
- Practical validation is successful bind/unbind of the PCI driver, suspend/resume, runtime PM, display probe, SR-IOV PF/VF workflows, and survivability-mode probe behavior.
