# Research: sources/linux/drivers/gpu/drm/xe/xe_sriov_pf_service.h

## Purpose
Declares PF service ABI lifecycle functions for SR-IOV VF/PF communication.

## Important APIs/Data Structures
The public interface includes service initialization, version printing, VF handshake, negotiated-version checks, and per-VF service reset.

## Control Flow
PF startup initializes supported ABI versions, VF relay handshakes record negotiated versions, service users check a required major/minor, and reset clears the VF connection.

## Dependencies
Depends on Linux integer types plus forward declarations for `xe_device` and `drm_printer`.

## Integration Points
Included by PF relay, debug, and reset code that must coordinate VF/PF ABI compatibility.

## Risks
No locking contract is expressed in the header, so callers need to respect the surrounding PF service/control serialization rules.

## Test/Build Signals
Compile coverage should include PF service implementation and callers; KUnit coverage is attached from the implementation file.
