# Research: sources/linux/drivers/gpu/drm/xe/xe_sriov.h

## Purpose
Declares common SR-IOV APIs and inline mode predicates.

## Important APIs/Data Structures
- Public functions for mode string, function name, early probe, info printing, init, and late init.
- `xe_device_sriov_mode()`, `xe_device_is_sriov_pf()`, and `xe_device_is_sriov_vf()` inline helpers.
- `IS_SRIOV_PF`, `IS_SRIOV_VF`, and `IS_SRIOV` convenience macros.

## Control Flow
Inline predicates assert the device mode has been initialized and then compare against PF/VF modes. PF helper is gated by `CONFIG_PCI_IOV`.

## Dependencies
Includes Xe assert, device types, and SR-IOV type definitions.

## Integration Points
Included broadly by code needing SR-IOV-specific behavior, such as query, ring ops, RTP, register save/restore, and PF modules.

## Risks
Calling mode predicates before `xe_sriov_probe_early()` initializes `__mode` triggers assertions. PF detection is false when PCI IOV support is compiled out.

## Test/Build Signals
Compiler coverage validates mode helper users across SR-IOV and non-SR-IOV builds.
