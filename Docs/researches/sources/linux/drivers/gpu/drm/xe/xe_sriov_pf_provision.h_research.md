# Research: sources/linux/drivers/gpu/drm/xe/xe_sriov_pf_provision.h

## Purpose
Declares the PF provisioning interface used by SR-IOV administrative code to set and query VF resources at device scope.

## Important APIs/Data Structures
The header exposes bulk and per-VF APIs for EQ, PT, priority, and VRAM, plus `xe_sriov_pf_provision_vfs()`, `xe_sriov_pf_unprovision_vfs()`, and `xe_sriov_pf_provision_set_mode()`. The inline `xe_sriov_pf_provision_set_custom_mode()` wraps the mode setter with `XE_SRIOV_PROVISIONING_MODE_CUSTOM`.

## Control Flow
Callers include this header, pass a PF `xe_device`, and receive standard negative errno results. The inline custom-mode helper centralizes the common transition used after manual provisioning changes.

## Dependencies
Depends on Linux integer types and `xe_sriov_pf_provision_types.h` for `enum xe_sriov_provisioning_mode`.

## Integration Points
Used by PF sysfs/debugfs controls, VF enable/disable handling, and any PF control path that needs to change or query VF resource allocations.

## Risks
The declarations assume callers already enforce PF-only context and valid VF identifiers where required; misuse can trigger assertions in the implementation.

## Test/Build Signals
Header coverage comes from building PF SR-IOV users. API compatibility should be checked by compiling sysfs, debugfs, and PF lifecycle callers together.
