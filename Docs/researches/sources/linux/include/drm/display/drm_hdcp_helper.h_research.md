# Research: sources/linux/include/drm/display/drm_hdcp_helper.h

## Purpose
This header declares DRM helper APIs around HDCP revocation checking and connector content-protection properties.

## Important APIs/data structures
- `drm_hdcp_check_ksvs_revoked(struct drm_device *dev, u8 *ksvs, u32 ksv_count)` checks KSVs against revocation data.
- `drm_connector_attach_content_protection_property(struct drm_connector *connector, bool hdcp_content_type)` attaches content-protection properties to a connector, optionally including HDCP content type.
- `drm_hdcp_update_content_protection(struct drm_connector *connector, u64 val)` updates the connector property value.
- The header includes `drm_hdcp.h` and forward declares DRM device and connector types.

## Control flow
Drivers attach content-protection properties during connector initialization. During authentication, they can check downstream KSVs for revocation and then update the connector property as protection state changes.

## Dependencies
It depends on HDCP constants/types from `drm_hdcp.h`, DRM device objects for revocation checks, and DRM connector/property infrastructure.

## Integration points
The API connects transport-specific HDCP implementations to generic DRM connector state visible to userspace. It also centralizes KSV revocation checks shared across HDMI/DP implementations.

## Risks
Drivers must keep property updates synchronized with actual authentication/encryption state. Revocation checks require accurate KSV lists and current SRM data. The property attach boolean controls content-type exposure, so passing the wrong value changes userspace ABI behavior.

## Test/build signals
Build signals are successful compilation of HDCP-capable connectors. Runtime signals include connector properties appearing as expected, revoked KSVs being rejected, and content-protection property transitions matching authentication state.
