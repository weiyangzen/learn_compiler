# Research: sources/linux/drivers/gpu/drm/hyperv/hyperv_drm_drv.c

## Purpose
- Implements the Hyper-V synthetic video DRM driver lifecycle.
- Coordinates PCI resource discovery, VMBus probe/remove/shutdown/suspend/resume, VRAM mapping, DRM device registration, and module init/exit ordering.

## Important APIs/Data Structures
- `hyperv_driver` defines the DRM driver features, shmem GEM helpers, file ops, dumb buffer creation, mmap, and driver identity.
- PCI matching targets the Hyper-V video PCI device and stores the probed PCI device as driver data for later resource lookup.
- `hyperv_setup_vram()` maps the PCI framebuffer resource and records base/size/MMIO metadata.
- VMBus callbacks are `hyperv_vmbus_probe()`, `hyperv_vmbus_remove()`, `hyperv_vmbus_shutdown()`, `hyperv_vmbus_suspend()`, and `hyperv_vmbus_resume()`.
- Module init registers PCI first, then VMBus; exit unregisters in reverse.

## Control Flow
- PCI probe is intentionally minimal and records the PCI device pointer for the VMBus-side DRM probe.
- VMBus probe allocates the DRM private object, associates the Hyper-V device, connects to the VSP, configures VRAM, initializes KMS, registers DRM, and starts DRM clients.
- Remove unregisters DRM, shuts down atomic state, releases VMBus connection, and closes the channel.
- Suspend disables mode config, closes the channel, and disconnects; resume reconnects, reannounces VRAM, and resumes mode config.

## Dependencies
- Depends on PCI, Hyper-V VMBus, DRM shmem helpers, DRM aperture helpers, DRM client setup, and the protocol/modeset functions declared in `hyperv_drm.h`.
- Uses the PCI device found by `hyperv_pci_probe()` to locate the framebuffer resource during VMBus probe.

## Integration Points
- Calls `hyperv_connect_vsp()` and `hyperv_update_vram_location()` from the protocol layer.
- Calls `hyperv_mode_config_init()` from the modeset layer.
- Registers both PCI and VMBus device tables for module autoloading.

## Risks
- The split PCI/VMBus probe model assumes the PCI device has probed before VMBus setup needs VRAM; ordering issues can fail probe.
- Resume must faithfully rebuild VSP state before mode-config resume, or scanout updates may target stale VRAM state.
- Resource cleanup spans DRM, VMBus channels, PCI mappings, and shmem objects, making remove/suspend error paths important.

## Test/Build Signals
- Build verifies DRM shmem and Hyper-V callback APIs.
- Runtime signals include successful VSP negotiation, VRAM mapping, DRM registration, framebuffer clients, suspend/resume cycles, and clean remove/shutdown in a Hyper-V VM.
