# Research: sources/linux/drivers/gpu/drm/xe/abi/gsc_mkhi_commands_abi.h

## Purpose
This header defines the Xe ABI for GSC MKHI commands, specifically the GFX service compatibility-version query.

## Important APIs/data structures
`HECI_MEADDRESS_MKHI` identifies the MKHI HECI client. `struct gsc_mkhi_header` contains group ID, command, reserved byte, and result. `MKHI_GROUP_ID_GFX_SRV` and `MKHI_GFX_SRV_GET_HOST_COMPATIBILITY_VERSION` identify the compatibility-version command. Request and response packets are `gsc_get_compatibility_version_in` and `gsc_get_compatibility_version_out`.

## Control flow
The host sends a packed request containing only the MKHI header. Firmware responds with the same header plus project major, compatibility major/minor, and reserved words. Callers inspect `result` and version fields to decide host/firmware compatibility.

## Dependencies
The file depends on `<linux/types.h>` and the GSC HECI transport that selects client ID 7 for MKHI messages.

## Integration points
Xe GSC initialization or compatibility checks use this ABI to query firmware service compatibility before enabling dependent features.

## Risks
The packet layout is packed firmware ABI. Reserved fields should be preserved/zeroed as expected by firmware. Compatibility policy must interpret major/minor fields consistently with firmware documentation.

## Test/build signals
Build signals are Xe GSC/MKHI command users compiling. Runtime signals include a successful compatibility-version query, sane version values, and expected behavior when firmware returns unsupported versions.
