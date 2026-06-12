# Research: sources/linux/drivers/gpu/drm/display/drm_hdcp_helper.c

## Purpose

This file provides shared HDCP helpers for revocation checking and DRM connector content-protection properties. It parses HDCP 1.4 and HDCP 2.x SRM firmware blobs, compares receiver KSVs against revoked IDs, creates Content Protection and HDCP Content Type properties, and emits userspace property notifications when kernel HDCP state changes.

## Important APIs/Data Structures

- `drm_hdcp_check_ksvs_revoked()` loads `display_hdcp_srm.bin`, parses it, and returns the number of matching revoked KSVs from a caller-supplied KSV list.
- `drm_connector_attach_content_protection_property()` creates or reuses connector enum properties for `"Content Protection"` and optionally `"HDCP Content Type"`.
- `drm_hdcp_update_content_protection()` updates `connector->state->content_protection` and sends a sysfs connector property event.
- `struct hdcp_srm_header` describes common SRM header fields consumed by the parser.
- Local helpers split HDCP 1.4 and HDCP 2 parsing, count variable revocation lists, allocate the revoked KSV list, and identify SRM versions.

## Control Flow

- `drm_hdcp_check_ksvs_revoked()` calls `drm_hdcp_request_srm()`, which uses `request_firmware_direct()` to read `display_hdcp_srm.bin` from the DRM device's firmware context.
- Missing firmware is treated as a non-error with zero revoked KSVs; malformed firmware returns a negative errno from SRM parsing.
- `drm_hdcp_srm_update()` distinguishes HDCP 1.4 and HDCP 2 SRMs by the first header byte and dispatches to the matching parser.
- The HDCP 1.4 parser validates minimum length, extracts VRL length, subtracts signature and length fields, counts KSV entries across VRLs, allocates one contiguous list, and copies each KSV block.
- The HDCP 2 parser validates its own length/signature layout, reads the two-byte encoded KSV count, allocates a list, and copies the KSV array after the count/reserved bytes.
- Revocation checking performs a nested compare of every revoked KSV against every supplied KSV and frees the temporary firmware-derived list.
- Property attachment creates enum properties lazily on `dev->mode_config`, attaches defaults to the connector object, and stores property pointers for reuse.

## Dependencies

- Firmware loading uses `<linux/firmware.h>` and the kernel firmware search path.
- HDCP constants, SRM structs, and endian helpers are defined in `<drm/display/drm_hdcp_helper.h>`.
- Connector property integration uses DRM core object/property headers, `drm_object_attach_property()`, and `drm_sysfs_connector_property_event()`.
- Logging uses `DRM_DEBUG`, `DRM_ERROR`, and connector/device DRM infrastructure.

## Integration Points

- Display drivers call `drm_hdcp_check_ksvs_revoked()` during HDCP authentication when validating receiver IDs from a sink or repeater topology.
- Drivers call `drm_connector_attach_content_protection_property()` during connector initialization to expose HDCP controls to userspace.
- HDCP worker/state-machine code calls `drm_hdcp_update_content_protection()` when authentication changes kernel state, such as Desired to Enabled or Enabled back to Desired.
- Userspace participates by supplying the SRM firmware file and by setting connector properties through the atomic/KMS property path.

## Risks

- The SRM parser trusts strict byte layouts from the HDCP specifications. Length or reserved-field mistakes correctly fail parsing, but malformed edge cases should remain a fuzzing target.
- Missing SRM firmware silently means no revocations are known. That is intentional, but security expectations depend on firmware deployment.
- `drm_hdcp_update_content_protection()` expects the mode-config connection mutex to be locked and warns otherwise; callers must respect the locking contract.
- Revocation matching is O(revoked count times input count), which is acceptable for typical SRM sizes but could become expensive with unusually large firmware and KSV lists.
- HDCP 1.4 parser returns success with zero revoked KSVs for a zero KSV count, while malformed VRL byte accounting is rejected. Callers should distinguish zero revocations from parser errors.

## Test/Build Signals

- Build signal: exported helpers must compile with DRM property, connector, and firmware support.
- Parser signal: valid HDCP 1.4 and HDCP 2 SRM blobs should populate expected KSV counts; short blobs, bad reserved bits, bad version identifiers, or invalid VRL lengths should return `-EINVAL`.
- Runtime signal: with a matching revoked KSV in `display_hdcp_srm.bin`, `drm_hdcp_check_ksvs_revoked()` should return a positive count and log the revoked KSV at debug level.
- Property signal: connectors initialized with content protection should expose `"Content Protection"` and, when requested, `"HDCP Content Type"` with the documented default enum values.
