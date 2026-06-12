# Research: sources/linux/drivers/gpu/drm/xe/xe_sriov_pf_service.c

## Purpose
Implements PF-side VF/PF service ABI version initialization, negotiation, connection tracking, reset, and diagnostic printing.

## Important APIs/Data Structures
Exports `xe_sriov_pf_service_init()`, `xe_sriov_pf_service_handshake_vf()`, `xe_sriov_pf_service_is_negotiated()`, `xe_sriov_pf_service_reset_vf()`, and `xe_sriov_pf_service_print_versions()`. It stores base/latest versions in `xe->sriov.pf.service.version` and per-VF negotiated versions in `xe->sriov.pf.vfs[vfid].version`.

## Control Flow
Initialization copies GuC relay base/latest ABI constants into PF state. During handshake, the PF returns latest for wildcard or too-new requests, rejects below-base requests, and currently rejects older-major multi-version negotiation with `-ENOPKG`. Success records the negotiated version; failure or reset clears it.

## Dependencies
Depends on GuC relay ABI version constants, SR-IOV PF VFID helpers, device type state, DRM printer output, and optional KUnit inclusion.

## Integration Points
Relay request handling calls the handshake path before VFs use PF services. Debug and status paths call the printer to show base/latest and active VF negotiated versions.

## Risks
The code asserts that older-major support is not implemented even though the protocol shape anticipates it. Per-VF version state must be reset on VF reset to avoid authorizing stale service capabilities.

## Test/Build Signals
`CONFIG_DRM_XE_KUNIT_TEST` includes `xe_sriov_pf_service_kunit.c`. Runtime tests should cover wildcard, too-new, below-base, same-major minor clamping, reset, and `is_negotiated()` checks.
