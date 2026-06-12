# Research: sources/linux/drivers/gpu/drm/drm_edid_load.c

## Purpose
`drm_edid_load.c` implements the firmware EDID override path behind the `drm.edid_firmware` module parameter. It lets connector probing bypass monitor DDC data and use a named EDID blob from firmware storage instead.

## Important APIs/Data Structures
- `edid_firmware[PATH_MAX]` is the module parameter backing store. Its documented meaning is to avoid monitor probing and use a specified `/lib/firmware` EDID blob.
- `edid_load()` is the local loader. It calls `request_firmware()`, wraps the firmware bytes with `drm_edid_alloc()`, validates with `drm_edid_valid()`, releases the firmware object, and returns either a `const struct drm_edid *` or `ERR_PTR()`.
- `drm_edid_load_firmware()` is the exported-to-core helper declared through DRM internal headers. It parses the module parameter and chooses the connector-specific or fallback firmware name.

## Control Flow
If `edid_firmware` is empty, `drm_edid_load_firmware()` returns `-ENOENT`. Otherwise it duplicates the parameter string, splits it on commas, and scans each token. Entries with a colon are treated as `connector-name:firmware-name`; the first matching connector name wins. Entries without a connector name are retained as fallback, with the last non-empty fallback winning. A trailing newline is stripped from the chosen name before `edid_load()` requests and validates the firmware.

`edid_load()` logs a connector-specific error if firmware lookup fails. On successful firmware retrieval, it logs the selected firmware EDID, allocates a private DRM EDID copy, rejects invalid EDID contents with `-EINVAL`, and always releases the firmware buffer before returning.

## Dependencies
The file depends on Linux firmware loading, module parameters, platform device declarations, and DRM connector/device/print/EDID APIs. It relies on `drm_edid_alloc()`, `drm_edid_valid()`, and `drm_edid_free()` from the EDID core file.

## Integration Points
`drm_edid.c` calls `drm_edid_load_firmware()` from its override lookup path after checking `connector->edid_override`. This means debugfs overrides have higher priority than firmware overrides, and firmware EDIDs feed the same connector update and mode-addition pipeline as DDC-read EDIDs.

## Risks
The parser uses prefix comparison up to the colon, so connector-name matching depends on the exact connector string and token formatting. Empty comma-separated tokens are ignored only for fallback selection. Firmware contents are trusted only after `drm_edid_valid()`, but the selected firmware name itself comes directly from a writable module parameter. A malformed parameter with only connector-specific nonmatches returns `-ENOENT`, which is expected but can make fallback behavior easy to misconfigure.

## Test/Build Signals
Build signals are successful compilation with firmware-class and DRM EDID support. Runtime signals include an empty parameter returning no firmware EDID, single fallback firmware loading, comma-separated fallback selection, connector-specific selection such as `HDMI-A-1:name.bin`, invalid firmware EDID rejection, and valid firmware EDIDs producing connector modes through the normal EDID update path.
