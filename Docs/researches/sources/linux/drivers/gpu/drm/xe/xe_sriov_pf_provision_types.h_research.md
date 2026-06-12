# Research: sources/linux/drivers/gpu/drm/xe/xe_sriov_pf_provision_types.h

## Purpose
Defines the small PF provisioning state carried in the SR-IOV PF device structure.

## Important APIs/Data Structures
`enum xe_sriov_provisioning_mode` distinguishes automatic VF provisioning from custom user-controlled provisioning. `struct xe_sriov_pf_provision` currently stores only the selected mode, and a static assertion fixes auto mode at zero.

## Control Flow
The mode value is read by auto provision/unprovision paths and changed by explicit administrative calls. Auto mode releases resources on VF disable, while custom mode preserves allocations across VF disable.

## Dependencies
Depends only on Linux build assertion support and is embedded by PF type definitions.

## Integration Points
Included by the PF provisioning API and `xe_sriov_pf_types.h`, making the mode part of `xe_device_pf`.

## Risks
Adding modes requires updating string conversion, sysfs/debugfs behavior, and transition rules; the zero-value assertion implies initialization by zeroing must remain valid.

## Test/Build Signals
Compile-time signal is the static assertion. Runtime coverage should confirm default zeroed PF state maps to automatic provisioning.
