# Research: sources/linux/drivers/gpu/drm/xe/xe_sriov_pf.h

## Purpose
Declares SR-IOV PF APIs with non-PCI-IOV stubs.

## Important APIs/Data Structures
- PF readiness/init/wait/lockdown/summary functions are declared when `CONFIG_PCI_IOV` is enabled.
- Stub implementations return false/0 or no-op when PCI IOV is disabled.

## Control Flow
No runtime implementation here beyond stubs. Build configuration selects real or stubbed PF behavior.

## Dependencies
Includes Linux types and forward-declares dentry, DRM printer, and Xe device.

## Integration Points
Used by common SR-IOV probing/init and debug/reporting paths.

## Risks
In non-PCI-IOV builds, PF functionality silently compiles to disabled/no-op behavior, so callers must rely on mode predicates and readiness results.

## Test/Build Signals
Both PCI IOV enabled and disabled builds should compile; stubs validate non-PF configurations.
