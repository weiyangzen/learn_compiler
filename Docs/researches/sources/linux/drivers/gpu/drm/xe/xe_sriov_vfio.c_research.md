# Research: sources/linux/drivers/gpu/drm/xe/xe_sriov_vfio.c

## Purpose
Exports a narrow PF migration/control bridge for the external `xe-vfio-pci` module.

## Important APIs/Data Structures
Exports PF lookup, migration support query, FLR/control stage wrappers, stop-copy size, and migration data read/write helpers. The macro `DEFINE_XE_SRIOV_VFIO_FUNCTION()` generates validation and runtime-PM wrapping for PF control calls.

## Control Flow
Each exported operation rejects non-PF devices and invalid VFIDs, takes a no-resume runtime PM guard, then delegates to the corresponding `xe_sriov_pf_control_*` or migration helper. Data read/write wrappers perform the same validation before calling PF migration transfer functions.

## Dependencies
Depends on the VFIO SR-IOV external header, Xe PCI PF lookup, runtime PM guards, PF helpers, PF control, and PF migration APIs.

## Integration Points
This is the module boundary used by `xe-vfio-pci` to drive VF migration state transitions and transfer migration streams.

## Risks
The exported ABI must stay in sync with `xe-vfio-pci`. Validation uses currently enabled VF count, so callers racing VF disable can receive `-EINVAL` or operate only while PF control state remains valid.

## Test/Build Signals
Build with module exports enabled and `xe-vfio-pci` consumers. Runtime coverage should exercise invalid PF/VFID rejection, FLR prepare/wait, suspend/resume, stop-copy/resume-data phases, and read/write error paths.
