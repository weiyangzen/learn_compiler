# Research: sources/linux/drivers/gpu/drm/xe/xe_huc_types.h

## Purpose
`xe_huc_types.h` defines the HuC state embedded in the Xe uC/GT structures.

## Important APIs/Data Structures
- `struct xe_huc` contains `struct xe_uc_fw fw` for generic firmware lifecycle state.
- `struct xe_huc` also contains `struct xe_bo *gsc_pkt`, the optional buffer object used to store input/output packets for GSC-based HuC authentication.

## Control Flow
- HuC initialization sets `fw.type`, initializes the generic firmware object, and may allocate `gsc_pkt`.
- Upload/authentication code consumes `fw.bo`, firmware status, and the GSC packet BO.
- Sanitization and debug printing operate through the embedded `fw`.

## Dependencies
- Includes `xe_uc_fw_types.h`.
- Forward-declares `struct xe_bo` for the GSC packet BO pointer.

## Integration Points
- Embedded as `gt->uc.huc` and accessed by HuC lifecycle, debugfs, and authentication code.
- `gsc_pkt` is shared between HuC auth command construction and GSC submission response parsing.

## Risks
- `gsc_pkt` is optional and absent on paths such as SR-IOV VF or non-GSC-auth firmware; auth code must check it.
- Firmware state transitions are owned by generic uC firmware helpers and must remain consistent with HuC-specific authentication state.

## Test/Build Signals
- Build validation is type availability for HuC implementation and embedding structures.
- Runtime validation includes correct allocation/use of `gsc_pkt` only when GSC authentication requires it.
