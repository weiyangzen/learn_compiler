# Research: sources/linux/drivers/gpu/drm/xe/xe_pci_types.h

## Purpose
`xe_pci_types.h` defines the static descriptor structures used by PCI probe to describe platforms, subplatforms, graphics IP, and media IP.

## Important APIs/Data Structures
- `struct xe_subplatform_desc` maps a subplatform enum/name to a PCI ID list.
- `struct xe_device_desc` captures platform-wide capabilities, memory limits, tile/GT topology, force-probe policy, and many feature flags.
- `struct xe_graphics_desc` describes graphics engine masks, fuse registers, multi-queue support, and graphics feature bits.
- `struct xe_media_desc` describes media engines and media feature bits.
- `struct xe_ip` binds an IP version, printable name, and descriptor pointer.

## Control Flow
There is no executable control flow. `xe_pci.c` instantiates these structures and copies their fields into `xe->info` during probe.

## Dependencies
The header includes Linux integer types and `xe_platform_types.h` for platform and subplatform enums.

## Integration Points
- `xe_pci.c` uses these types for all static platform tables and GMD_ID-selected IP tables.
- Downstream subsystems consume `xe->info` fields that originate in these descriptors.
- Subplatform descriptors are used by PCI ID matching to specialize behavior within a platform.

## Risks
- Bitfield width limits such as `max_remote_tiles:2` and `max_gt_per_tile:2` constrain representable topology.
- Adding a feature flag here requires corresponding initialization in `xe_pci.c`; otherwise descriptor data will be ignored.
- Descriptor field names are broad, so stale or copied values can misconfigure unrelated subsystems.

## Test/Build Signals
- Compile coverage catches missing fields or enum names in descriptor initializers.
- Probe debug logs and feature-dependent subsystem initialization validate that descriptor values propagated correctly.
