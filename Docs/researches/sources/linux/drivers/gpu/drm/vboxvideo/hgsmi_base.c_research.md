# Research: sources/linux/drivers/gpu/drm/vboxvideo/hgsmi_base.c

## Purpose
Implements common HGSMI guest-to-host command helpers for VirtualBox graphics setup, capability reporting, configuration queries, and cursor shape updates.

## Important APIs/Data Structures
- `hgsmi_report_flags_location()` tells the host where guest VRAM host flags live.
- `hgsmi_send_caps_info()`, `hgsmi_test_query_conf()`, and `hgsmi_query_conf()` exchange capability/configuration commands.
- `hgsmi_update_pointer_shape()` uploads cursor visibility, hotspot, dimensions, and pixel/mask data.

## Control Flow
- Each helper allocates a host command buffer from the guest HGSMI pool, fills a protocol struct, submits through `hgsmi_buffer_submit()`, checks or copies the result, then frees the buffer.
- Cursor upload computes the AND mask plus XOR/ARGB payload size when a shape is present and maps VirtualBox status codes to Linux errno values.

## Dependencies
- Depends on VirtualBox status codes, HGSMI channel ids, HGSMI setup structs, VBVA protocol structs, and buffer allocation/submission from `vbox_hgsmi.c`.

## Integration Points
- Called by mode probing, hardware init, cursor plane updates, and capability reporting paths.

## Risks
- Protocol sizes and the historical 4-byte cursor allocation padding are compatibility-sensitive.
- Host return codes are trusted after submission; unexpected values map to `-EINVAL`.

## Test/Build Signals
- Runtime signals include successful HGSMI config query test, accepted capability reports, and visible cursor updates inside the VM host window.
