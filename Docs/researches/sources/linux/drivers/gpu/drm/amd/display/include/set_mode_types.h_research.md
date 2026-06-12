# Research: sources/linux/drivers/gpu/drm/amd/display/include/set_mode_types.h

## Purpose
Defines HDMI infoframe packet status and a packed AVI info packet representation used by display mode-setting code.

## Important APIs/data structures
`enum info_frame_flag` marks invalid, valid, reset, and scan-type-update packet states. `struct hdmi_info_frame_header` stores type, version, and length. `struct info_packet_raw_data` stores raw header bytes and 28 secondary bytes. `union hdmi_info_packet` overlays a bitfield AVI infoframe view with raw packet data.

## Control flow
No executable logic is defined. Producers can fill semantic AVI bitfields or raw bytes, then mode-setting/transmitter code sends the resulting packet.

## Dependencies
Includes `dc_types.h` and Linux HDMI definitions from `<linux/hdmi.h>`. Uses packed pragmas to match wire layout.

## Integration points
Used by HDMI mode-set paths, infoframe construction, and stream encoder programming. The raw form is compatible with lower-level packet transmission structures.

## Risks
Packed bitfield layout is compiler and endian sensitive. Any mismatch between bitfield naming and HDMI spec byte positions can produce invalid AVI infoframes. The raw payload is fixed at 28 bytes, so length handling must stay bounded.

## Test/build signals
Builds should verify HDMI definitions and DC types are available. Runtime signals include correct AVI infoframe checksums, colorimetry, scan, VIC, pixel repetition, and bar data on HDMI analyzers or sink behavior.
