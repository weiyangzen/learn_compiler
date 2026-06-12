# Research: sources/linux/drivers/gpu/drm/imagination/pvr_stream.c

## Purpose
This file decodes user-provided PowerVR command streams into firmware command structures, applying device feature and quirk rules while validating stream length, alignment, extension headers, and required quirk payloads.

## Important APIs/Data Structures
- `pvr_stream_process()`: main entry point that fills a destination firmware structure from a byte stream and a `pvr_stream_cmd_defs` descriptor.
- `pvr_stream_create_musthave_masks()`: precomputes required extension header masks based on UAPI quirks.
- `struct pvr_stream_def`, `pvr_stream_ext_def`, `pvr_stream_ext_header`, and `pvr_stream_cmd_defs` from `pvr_stream.h` describe decode layout.
- Extension header fields use `PVR_STREAM_EXTHDR_*` masks from firmware stream headers.

## Control Flow
`pvr_stream_process()` reads the main stream length and required zero padding, decodes fixed fields through `pvr_stream_process_1()`, and then optionally decodes extension headers. Each field is aligned to its natural width before copying into the destination structure. Extension processing validates header type, valid bits, matching UAPI quirks, and clears per-device must-have masks until all required extension bits are seen.

## Dependencies
- `pvr_device_has_feature()` and `pvr_device_has_uapi_quirk()` through `pvr_device.h`.
- Firmware stream header constants from `pvr_rogue_fwif_stream.h`.
- Linux alignment, slab, and type helpers.
- UAPI command stream structures from `pvr_drm.h`.

## Integration Points
- Job submission paths use this decoder with definitions from `pvr_stream_defs.c` to construct `rogue_fwif_cmd_*` payloads.
- Device initialization should call `pvr_stream_create_musthave_masks()` after feature/quirk discovery.
- Firmware command structures receive data in the exact member order described by the stream definitions.

## Risks
- The stream ABI is order-sensitive; adding fields in the wrong position breaks userspace compatibility.
- Destination offset checks only ensure the field starts inside the structure; definitions must still use correct sizes and array lengths.
- Missing quirk extension data is rejected only when must-have masks are set correctly.
- Alignment and padding mismatches between userspace and this decoder produce `-EINVAL`.

## Test/Build Signals
- No dedicated tests are present in the listed files.
- Build checks type references through stream definitions.
- Runtime signals are `-EINVAL` on malformed streams and successful firmware command construction on valid submissions.
