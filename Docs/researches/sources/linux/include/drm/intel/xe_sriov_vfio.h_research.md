# Research: sources/linux/include/drm/intel/xe_sriov_vfio.h

## Purpose
Declares the interface between Intel xe SR-IOV physical-function support and VFIO migration/reset flows for virtual functions.

## Important APIs/Data Structures
APIs include PF lookup, migration support probing, VF FLR prepare/wait, suspend/resume, stop-copy enter/exit, resume-data enter/exit, error state transition, migration data read/write, and stop-copy size estimation.

## Control Flow
VFIO-facing code obtains the PF `xe_device` from a VF `pci_dev`, verifies migration support, coordinates FLR or migration state transitions, streams migration data, and resumes or errors the VF as needed.

## Dependencies
Depends on Linux types and forward declarations for `struct pci_dev` and `struct xe_device`; data read/write use user pointers in prototypes.

## Integration Points
Integrates VFIO device migration with xe PF control of SR-IOV VFs across tiles/GTs.

## Risks
`vfid` must be nonzero and map to a valid VF. Migration and FLR sequences are stateful; missing enter/exit or timeout handling can leave a VF paused, inconsistent, or in error state.

## Test/Build Signals
Build signals are prototype visibility to xe/VFIO code. Runtime signals include successful migration state transitions, finite FLR waits, read/write byte counts, and error-state recovery through reset.
