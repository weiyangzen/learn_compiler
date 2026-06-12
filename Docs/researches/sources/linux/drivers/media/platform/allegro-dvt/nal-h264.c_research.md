# Research: sources/linux/drivers/media/platform/allegro-dvt/nal-h264.c

## Purpose
This file converts between H.264 NAL units and C structures for SPS, PPS, and filler data. The Allegro encoder uses it to generate parameter-set NAL units when firmware-provided encoded output does not include them.

## Important APIs/Data Structures
The exported APIs are `nal_h264_write_sps()`, `nal_h264_read_sps()`, `nal_h264_write_pps()`, `nal_h264_read_pps()`, `nal_h264_write_filler()`, and `nal_h264_read_filler()`. Internal syntax walkers include `nal_h264_rbsp_hrd_parameters()`, `nal_h264_rbsp_vui_parameters()`, `nal_h264_rbsp_sps()`, and `nal_h264_rbsp_pps()`. NAL unit types covered are SPS, PPS, and filler data.

## Control Flow
Each public function initializes an `rbsp` with read or write operations, consumes or emits a four-byte start-code prefix, handles the H.264 NAL header, walks the relevant RBSP syntax structure, then finalizes with trailing bits. Read paths validate key header fields for SPS and filler data. Filler writers fill available space with `0xff` bytes while reserving room for NAL termination.

## Dependencies
The file depends on Linux kernel helpers, V4L2 controls, `nal-h264.h`, and `nal-rbsp.h`. It exports symbols for use inside or beyond the Allegro module link context.

## Integration Points
`allegro-core.c` calls `nal_h264_write_sps()`, `nal_h264_write_pps()`, and `nal_h264_write_filler()` while finishing encoded frames. H.264 metadata values originate from V4L2 controls and channel state, then flow through `struct nal_h264_sps` and `struct nal_h264_pps`.

## Risks
Unsupported syntax is deliberately rejected, including scaling matrices and unexpected POC types. Some parser loops use syntax-provided counts against fixed arrays, so broadening parser inputs would require bounds checks. `nal_h264_read_pps()` skips header validation compared with SPS/filler, which is acceptable for controlled use but weaker for untrusted streams.

## Test/Build Signals
Compilation with `CONFIG_VIDEO_ALLEGRO_DVT` exercises the APIs. Runtime signals include successful IDR frames with prepended SPS/PPS and no "not enough space" errors from Allegro frame completion. Parser users should see negative errors for malformed start codes, wrong NAL unit types, or unsupported syntax.
