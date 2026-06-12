# Research: sources/linux/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_dio.c

## Purpose
Implements the DIO `link_hwss` backend for classic DCN Display Input Output paths. It programs stream encoders, link encoders, DP/HDMI/DVI/LVDS stream attributes, DP PHY output, MST payload tables, and audio packet control through encoder function tables.

## Important APIs/Data Structures
- Exports DIO helpers such as `setup_dio_stream_encoder`, `reset_dio_stream_encoder`, `setup_dio_stream_attribute`, `enable_dio_dp_link_output`, `disable_dio_link_output`, `set_dio_dp_link_test_pattern`, `set_dio_dp_lane_settings`, audio helpers, and `update_dio_stream_allocation_table`.
- Defines static `dio_link_hwss`, a `struct link_hwss` vtable with common hooks and DP-specific `ext` hooks.
- Uses `struct pipe_ctx`, `struct dc_link`, `struct link_resource`, `struct link_encoder`, `struct stream_encoder`, `struct dc_link_settings`, and `struct link_mst_stream_allocation_table`.

## Control Flow
- Stream setup resolves the DIO link encoder from `pipe_ctx->link_res.dio_link_enc` or `link_enc_cfg_get_link_enc()` when unified assignment is disabled, connects DIG back-end/front-end for non-RGB signals, traces DP sequencing, enables the stream, maps stream encoder to transmitter, sets input mode, and enables FIFO.
- Stream reset performs the inverse: FIFO off, input mode zeroed, stream disabled, DIG disconnected for non-RGB, and DP trace emitted.
- Attribute setup dispatches by signal type to DP, HDMI, DVI, or LVDS stream encoder callbacks.
- DP output enable chooses SST or MST encoder callback, while output disable and link test/lane updates delegate to link encoder callbacks and emit trace events.
- Audio setup selects DP or HDMI setup; enable/disable mutes and toggles packet generation by signal type.

## Dependencies
- Includes `link_hwss_dio.h`, `core_types.h`, and `link_enc_cfg.h`.
- Depends on DC signal helpers (`dc_is_dp_signal`, `dc_is_hdmi_tmds_signal`, etc.), encoder callback tables, `link_srv->dp_trace_source_sequence`, and link encoder assignment configuration.

## Integration Points
- `get_dio_link_hwss()` exposes the vtable to HWSS selection code.
- `can_use_dio_link_hwss()` determines availability from either `link->link_enc` or `link_res->dio_link_enc`.
- DPMS code calls these hooks through `get_link_hwss()` for link enable/disable, MST allocation updates, stream setup, and audio sequencing.

## Risks
- Most functions assume encoder callback pointers are valid after basic link encoder resolution; missing callbacks can cause null dereferences except where explicitly guarded.
- Incorrect unified/non-unified link encoder selection can program the wrong transmitter.
- DP trace calls assume `link_srv` is initialized and can hide real sequencing bugs if trace-only order is changed.

## Test/Build Signals
- Build coverage should compile this file with both unified and non-unified link encoder assignment configurations.
- Runtime signals include DP trace sequence ordering, MST allocation updates, audio mute/unmute behavior, and display bring-up/blanking on DP, HDMI, DVI, and LVDS.
