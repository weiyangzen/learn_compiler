# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-vid-common.c

## Purpose
Provides shared video helpers for vivid capture and output devices. It owns the supported pixel-format table, DV timing capability, single-planar to multi-planar conversion helpers, loopback connection checks, source-change event dispatch, selection clamping, format enumeration, standard/timing getters, EDID getter, and event subscription handling.

## Important APIs/Data Structures
Key data includes `vivid_dv_timings_cap` and the large `vivid_formats[]` table of `struct vivid_fmt` entries describing fourcc, plane count, buffer count, bit depth, chroma downsampling, color encoding, alpha masks, and data offsets. Exported helpers include `vivid_get_format`, `vivid_output_is_connected_to`, `vivid_input_is_connected_to`, `vivid_vid_can_loop`, `vivid_send_input_source_change`, `vivid_send_source_change`, `fmt_sp2mp`, `fmt_sp2mp_func`, `vivid_vid_adjust_sel`, `vivid_enum_fmt_vid`, `vidioc_g_std`, `vidioc_g_dv_timings`, `vidioc_enum_dv_timings`, `vidioc_dv_timings_cap`, `vidioc_g_edid`, and `vidioc_subscribe_event`.

## Control Flow
Format lookup scans `vivid_formats[]` and filters multi-planar-only formats when the device is not in multiplanar mode. Loopback checks walk configured input/output instance mappings and require matching streaming state, rectangles, fourcc, field mode, and compatible SDTV standard. Format enumeration exposes color-space-conversion flags for capture formats. EDID read validates pad/type, resolves receiver state, copies requested blocks, and rewrites the source physical address for transmitter-side reads when a CEC adapter is attached.

## Dependencies
Depends on Linux V4L2 common headers, V4L2 event APIs, DV timing helpers, and local `vivid-core.h` plus `vivid-vid-common.h`. It also relies on CEC EDID helpers through vivid core state.

## Integration Points
Both `vivid-vid-cap.c` and `vivid-vid-out.c` use this file for format lookup, format enumeration, EDID/timing support, and loopback compatibility. Core vivid control code uses source-change helpers when input/output routing changes.

## Risks
The format table is central: incorrect `buffers`, `planes`, `bit_depth`, `vdownsampling`, or `data_offset` values propagate into vb2 plane sizing and test-pattern layout. Loopback only works for exact geometry and field/format matches, so subtle state mismatches cause intentional noise instead of copied output. EDID block bounds and checksum rewriting must remain exact to avoid invalid HDMI behavior.

## Test/Build Signals
Build signals are successful linking against capture and output objects. Runtime signals include correct format enumeration counts in single- and multi-planar modes, valid DV timing capabilities, successful source-change events, valid EDID reads with updated transmitter SPA bytes, and loopback becoming active only for compatible input/output pairs.
