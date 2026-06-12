# Research: sources/linux/drivers/gpu/drm/xe/xe_configfs.c

## Purpose
`xe_configfs.c` implements the Xe configfs subsystem under `/sys/kernel/config/xe`. It lets administrators preconfigure per-PCI-device Xe probe behavior before driver binding, including GT/engine availability, survivability mode, PSMI, context restore workaround batch buffers, and SR-IOV PF policy.

## Important APIs/Data Structures
- `struct xe_config_group_device` wraps a configfs group, optional `sriov` child group, mutable `xe_config_device` settings, a mutex, matched device descriptor, and tentative SR-IOV mode.
- `device_defaults` and `set_device_defaults()` define fallback values, with max VFs seeded from the module parameter when PCI IOV is enabled.
- `engine_info[]` maps textual classes (`rcs`, `bcs`, `vcs`, `vecs`, `ccs`, `gsccs`) to engine masks and engine classes.
- Attribute handlers parse/show `survivability_mode`, `gt_types_allowed`, `engines_allowed`, `enable_psmi`, `ctx_restore_mid_bb`, `ctx_restore_post_bb`, and SR-IOV attributes.
- Query APIs include `xe_configfs_check_device()`, GT/engine/PSMI getters, context restore BB getters, `xe_configfs_admin_only_pf()`, and `xe_configfs_get_max_vfs()`.

## Control Flow
Module init registers a configfs subsystem named `xe`. Users create a group named by canonical PCI BDF. `xe_config_make_device_group()` validates the BDF, resolves PF/VF identity, checks whether the Xe PCI ID table supports the device, allocates group state, applies defaults, and adds an `sriov` subgroup when applicable. Attribute stores parse input, take the device mutex, reject writes once the PCI function is bound, and update config state. Probe-time query helpers locate the configfs group for the `pci_dev`, read settings, put the group reference, and return defaults when absent.

## Dependencies
The file depends on Linux configfs, PCI lookup/SR-IOV helpers, module parameters, Xe PCI descriptors, GT and hardware-engine type constants, MI command encoding for register-load workaround batches, and default constants.

## Integration Points
PCI probe code can call `xe_configfs_check_device()` for diagnostics and then consume getters to filter GTs/engines, enable survivability mode or PSMI, set SR-IOV behavior, and inject context restore commands. The configfs subsystem is registered and unregistered from module lifecycle code.

## Risks
BDF parsing and PF/VF remapping are security-sensitive because they choose which physical function receives configuration. Stores rely on `is_bound()` to prevent changing live devices. Workaround batch parsing accepts raw command/register data, so validation is intentionally strict but still powerful. The shared allocation layout for per-class BB arrays requires careful `krealloc()`/pointer partitioning.

## Test/Build Signals
Build matrix should cover configfs and PCI IOV combinations. Runtime tests should create valid/invalid BDF groups, verify writes fail after binding, check engine/GT parsing including wildcard instances, verify SR-IOV attribute visibility, and confirm getters return defaults when no group exists.
