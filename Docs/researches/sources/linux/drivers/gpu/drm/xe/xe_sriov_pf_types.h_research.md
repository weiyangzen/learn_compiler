# Research: sources/linux/drivers/gpu/drm/xe/xe_sriov_pf_types.h

## Purpose
Defines device-level PF SR-IOV state and per-VF metadata stored under `xe_device`.

## Important APIs/Data Structures
`struct xe_sriov_metadata` stores each VF kobject, negotiated service version, and migration state. `struct xe_device_pf` stores admin-only mode, supported VF counts, enable guard, master lock, provisioning, migration, service, sysfs root, and the VF metadata array.

## Control Flow
PF initialization allocates and initializes this state; provisioning, service, migration, sysfs, and control paths then update their owned substructures during VF lifecycle operations.

## Dependencies
Depends on mutex, guard, provisioning types, service types, migration types, and kobject forward declarations.

## Integration Points
This is the common state container referenced by PF provisioning, service, sysfs, migration, debugfs, and helper modules.

## Risks
Several fields have independent lifetime rules: kobjects are devm/kobject managed, migration state has its own synchronization, and `master_lock` protects cross-GT configuration. Confusing these ownership boundaries can cause leaks or races.

## Test/Build Signals
Compile coverage validates embedded type availability. Runtime coverage should check PF initialization, VF metadata allocation for `totalvfs + PFID`, sysfs cleanup, and lock usage around config changes.
