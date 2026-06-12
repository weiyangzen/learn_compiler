# Research: sources/linux/drivers/staging/media/atomisp/pci/runtime/isys/interface/ia_css_isys_comm.h

## Purpose
This header defines shared ISYS communication types and a stream-ID helper used between host runtime and SP-visible virtual input-system structures.

## Important APIs/data structures
`SH_CSS_NODES_PER_THREAD` and `SH_CSS_MAX_ISYS_CHANNEL_NODES` bound stream node capacity. `ia_css_isys_stream_h` is a pointer to `virtual_input_system_stream_t`, `ia_css_isys_stream_cfg_t` aliases `virtual_input_system_stream_cfg_t`, and `ia_css_isys_error_t` is a `bool`. `ia_css_isys_generate_stream_id()` combines SP thread ID and per-channel stream index.

## Control flow
Callers generate stream IDs as `sp_thread_id * IA_CSS_STREAM_MAX_ISYS_STREAM_PER_CH + stream_id`, then pass those IDs to stream create/register APIs.

## Dependencies
It depends on input-system global types, platform support, and stream-public limits.

## Integration points
Virtual ISYS stream creation stores the generated ID in stream handles. CSI RX registration uses the ID to mark active streams in pipeline IO status bitmaps.

## Risks
The stream-ID helper does no range checks; callers must ensure the resulting ID remains below `SH_CSS_MAX_ISYS_CHANNEL_NODES`. Boolean error typing can invert expectations for code accustomed to zero-on-success.

## Test/build signals
Tests should verify generated IDs across thread and stream boundaries and ensure register/create paths reject IDs beyond the max node count.
