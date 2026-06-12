# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_topology.h

## Purpose

This header defines KFD topology structures shared between CRAT parsing, topology sysfs, GPU discovery, and capability updates. It describes HSA node, memory, cache, io-link, performance, and system properties, plus helpers for creating/releasing topology devices and updating SVM support.

## Important APIs and Data Structures

- `KFD_TOPOLOGY_PUBLIC_NAME_SIZE` sizes the public node name.
- Debug watch address mask macros encode GC-version-specific watchpoint capabilities.
- `struct kfd_node_properties` holds CPU/GPU node properties: counts, capabilities, debug properties, queue and memory sizes, clocks, PCI IDs, render minor, SDMA counts, firmware-dependent fields, and name.
- `struct kfd_mem_properties`, `struct kfd_cache_properties`, `struct kfd_iolink_properties`, and `struct kfd_perf_properties` are list entries with sysfs attributes for topology subdirectories.
- `struct kfd_topology_device` aggregates node properties, property lists, GPU binding, sysfs kobjects/attributes, and CRAT OEM identity.
- `struct kfd_system_properties` tracks global topology sysfs state and generation.
- `struct dmi_mem_device` models SMBIOS memory-device records used to augment CPU memory properties.
- Public prototypes create and release topology device lists and update SVM support properties when HSA is enabled.

## Control Flow

The header itself only declares structures and API boundaries. Runtime control flow is implemented by `kfd_topology.c`: CRAT parsing allocates `kfd_topology_device` entries and property lists, GPU discovery binds `struct kfd_node` pointers, and sysfs reads project these structures to userspace.

## Dependencies

The header includes Linux DMI, types, list, and KFD sysfs definitions, plus `kfd_crat.h` for CRAT constants. It references `struct kfd_node`, `struct amdgpu_device`, kobjects, attributes, and CRAT OEM length macros supplied by included or surrounding headers.

## Integration Points

CRAT parsing fills these structures. Topology sysfs stores kobject and attribute handles inside them. KFD GPU add/remove logic updates the GPU binding and node properties. SVM capability updates use `kfd_update_svm_support_properties()`. Other KFD components can look up topology devices or enumerate KFD nodes through functions implemented in the C file.

## Risks

These structures are part of a broad internal ABI. Adding fields may require sysfs output changes and initialization in CRAT and non-CRAT augmentation paths. Direct list or kobject manipulation outside the topology implementation can break lifetime rules. The no-HSA inline SVM updater intentionally does nothing.

## Test and Build Signals

Compile signals include successful inclusion from CRAT, topology, and KFD device code. Runtime validation comes from correct sysfs rendering of node, memory, cache, io-link, p2p, and system properties, plus successful device add/remove without leaked property list entries or kobjects.
