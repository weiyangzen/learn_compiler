# Research: sources/linux/drivers/gpu/drm/xe/xe_sriov_vf_types.h

## Purpose
Defines VF-specific SR-IOV state embedded in the Xe device.

## Important APIs/Data Structures
`struct xe_sriov_vf_relay_version` stores the negotiated PF ABI version. `struct xe_device_vf` stores PF version, migration disabled state, and `struct xe_sriov_vf_ccs` CCS migration data.

## Control Flow
VF initialization and relay handshakes populate this state, migration capability checks read the disabled flag, and CCS initialization fills the CCS substructure.

## Dependencies
Depends on Linux types, workqueue types, and VF CCS type definitions.

## Integration Points
Referenced by VF init, VF relay/service logic, VF CCS, and generic SR-IOV device state.

## Risks
The migration disabled flag is a coarse gate; features must check it before assuming PF/VF restore support is usable.

## Test/Build Signals
Compile coverage comes from VF mode builds. Runtime coverage should observe PF ABI negotiation and migration disable conditions.
