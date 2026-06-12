# Research: sources/linux/include/drm/drm_edid.h

## Purpose
`drm_edid.h` defines EDID data layout constants and structures, plus APIs for reading, validating, duplicating, decoding, matching, and applying EDID data to DRM connectors and modes.

## Important APIs/Data Structures
The header defines EDID block size, DDC addresses, extension tags, timing structures (`est_timings`, `std_timing`, `detailed_pixel_timing`, `detailed_non_pixel`, `detailed_timing`), EDID feature bit masks, HDMI 2.1, VRR, DSC, and deep-color flags, `enum drm_edid_quirk`, `struct drm_edid_product_id`, raw `struct edid`, `struct drm_edid_ident`, and `struct cea_sad`. APIs include EDID-to-audio extraction, HDMI infoframe generation, manufacturer/panel ID encode/decode helpers, DDC probing, legacy `struct edid` read/duplicate/add-modes functions, monitor/audio detection, mode lookup, and the newer opaque `struct drm_edid` allocation/read/update/match functions.

## Control Flow
Connector probing reads EDID from DDC, switcheroo, custom block readers, or a base-block reader. The EDID is validated, connector display info is updated, modes are added, and audio or HDMI infoframe helpers derive sink capabilities. Matching helpers support panel-specific quirks or identification through encoded vendor/product IDs.

## Dependencies
The header includes `linux/types.h` and forward-declares connector, device, display mode, printer, HDMI infoframe types, quantization range, and I2C adapter.

## Integration Points
It is used by connector detect/get_modes paths, HDMI/DP audio setup, infoframe programming, mode validation, panel quirk handling, and display capability reporting. It also feeds ELD generation through audio descriptors consumed by `drm_eld.h`.

## Risks
EDID data is untrusted sink-provided input; validation, length checks, checksum handling, and extension parsing are critical. Packed layout and endian fields must match the EDID wire format. Legacy raw `struct edid` APIs coexist with newer opaque `struct drm_edid` APIs, so ownership and lifetime must be clear.

## Test/Build Signals
Test signals include EDID checksum/header validation, DDC probe success/failure, malformed extension handling, mode list generation, HDMI/audio detection, panel ID matching, quirk application, and infoframe generation from modes. Build should catch packed-structure and prototype regressions.
