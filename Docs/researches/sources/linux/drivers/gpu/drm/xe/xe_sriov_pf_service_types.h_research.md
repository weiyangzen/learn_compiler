# Research: sources/linux/drivers/gpu/drm/xe/xe_sriov_pf_service_types.h

## Purpose
Defines PF service ABI version storage used for SR-IOV VF/PF negotiation.

## Important APIs/Data Structures
`struct xe_sriov_pf_service_version` stores a 16-bit major/minor pair. `struct xe_sriov_pf_service` stores base and latest versions supported by the PF driver.

## Control Flow
The service implementation initializes the base/latest fields early and compares VF requested versions against them during handshake.

## Dependencies
Uses Linux integer types and is included by PF metadata/type headers.

## Integration Points
Embedded in `struct xe_device_pf` for global PF support and in per-VF metadata for negotiated versions.

## Risks
The type can represent multiple major versions, but the implementation currently does not support older-major negotiation, so consumers must not infer multi-version dispatch exists.

## Test/Build Signals
Build checks come from PF service users. Runtime signals are visible through ABI negotiation and PF version debug output.
