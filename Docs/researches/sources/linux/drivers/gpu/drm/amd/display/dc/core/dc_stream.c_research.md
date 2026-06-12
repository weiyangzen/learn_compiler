# Research: sources/linux/drivers/gpu/drm/amd/display/dc/core/dc_stream.c

## Purpose

`dc_stream.c` manages `struct dc_stream_state`, the display-core object describing a display stream derived from a sink. It covers stream construction/copy/lifetime, signal and audio-info derivation, current-state status lookup, cursor programming, writeback management, vblank/scanout queries, DP/HDMI metadata helpers, DSC/resource entry points, 3DLUT allocation, and flickerless refresh-rate calculations.

## Important APIs and Data Structures

- Stream lifetime: `dc_create_stream_for_sink`, `dc_stream_construct`, `dc_copy_stream`, `dc_stream_retain`, `dc_stream_release`, `dc_stream_destruct`, and `dc_stream_assign_stream_id`.
- Status lookup: `dc_stream_get_status` and `dc_stream_get_status_const`.
- Cursor APIs: `dc_stream_check_cursor_attributes`, `dc_stream_set_cursor_attributes`, `dc_stream_program_cursor_attributes`, `dc_stream_set_cursor_position`, and `dc_stream_program_cursor_position`.
- Writeback APIs: `dc_stream_add_writeback`, `dc_stream_fc_disable_writeback`, and `dc_stream_remove_writeback`.
- Timing/metadata APIs: `dc_stream_get_vblank_counter`, `dc_stream_send_dp_sdp`, `dc_stream_get_scanoutpos`, `dc_stream_dmdata_status_done`, and `dc_stream_set_dynamic_metadata`.
- Resource/color helpers: `dc_stream_add_dsc_to_resource`, `dc_stream_get_pipe_ctx`, `dc_stream_log`, `dc_stream_get_3dlut_for_stream`, `dc_stream_release_3dlut_for_stream`, and `dc_stream_init_rmcm_3dlut`.
- Flickerless refresh helpers use `stream->lumin_data`, `LUMINANCE_DATA_TABLE_SIZE`, current timing, and fixed/integer interpolation.

## Control Flow

Stream construction retains the sink, copies link/context/sink patch data, translates EDID audio modes into `stream->audio_info`, initializes fallback audio port IDs, seeds default DSC configuration, derives signal type through `update_stream_signal`, sets transfer-function bypass, and assigns a stream ID. Copying duplicates the full stream, allocates fresh scratch storage, retains the sink, assigns a new stream ID, and may clear dynamic link-encoder assignment until commit.

Cursor attribute programming validates stream and address, optionally rejects oversized hardware cursors for SubVP/SRAM limits, stores attributes, exits/restores low-power idle state, locks cursor programming or uses DMUB cursor offload, updates every current-state pipe for the stream, sends DMUB cursor info, and optionally updates SDR white level. Cursor position programming follows a similar pipe walk, with added visual-confirm color updates and manual DRR trigger support.

Writeback addition validates stream and DWB pipe index, points writeback transfer function at the stream output transfer function, updates or appends `writeback_info`, updates bandwidth, and invokes hardware enable/update callbacks. Removal compacts enabled writeback entries, recalculates bandwidth, and disables the hardware pipe if present. Frame-capture disable only toggles the DWBC frame-capture function.

Metadata and timing helpers walk `dc->current_state->res_ctx.pipe_ctx` to locate a pipe for the stream, then call timing-generator, HWSS, HUBP, or DMUB-service functions. Dynamic metadata is restricted to HDMI/DP streams with a DM data engine and a valid HUBP.

3DLUT helpers linearly scan `dc->res_pool->rmcm_3dlut`, return an existing stream-owned entry, optionally allocate a free one, and release ownership on stream removal.

Flickerless refresh logic interpolates between luminance table points, computes brightness deltas for static/gaming criteria, and converts safe refresh rates to vtotal deltas. Invalid luminance data generally returns zero or false.

## Dependencies

This file includes `dm_services.h`, `basics/dc_common.h`, `dc.h`, `core_types.h`, `resource.h`, `ipp.h`, `timing_generator.h`, `dc_dmub_srv.h`, `dc_state_priv.h`, `dc_stream_priv.h`, and `dc_fpu.h`. It depends heavily on `dc->hwss` callbacks, DMUB cursor/data services, resource pool objects (`dwbc`, `rmcm_3dlut`, `funcs`), timing-generator callbacks, `dc_state_get_stream_status`, and signal-classification helpers.

## Integration Points

`dc_state.c` creates, retains, releases, and queries streams, including phantom streams. `dc_resource.c` validates, maps, logs, and releases stream resources and calls `dc_stream_release_3dlut_for_stream` during stream removal. Hardware programming flows call into this file for cursor, writeback, metadata, scanout, and vblank operations after a stream is present in `dc->current_state`. DML2 callbacks consume flickerless vtotal helpers through resource callback registration.

## Risks

- Many functions assume the stream exists in `dc->current_state`; missing or stale current-state pipe mappings can lead to silent no-op, zero return values, or failed programming.
- Cursor programming touches all pipes for a stream and has separate lock/offload paths; ODM and cursor-offload state must stay consistent.
- `dc_stream_program_cursor_position` stores `old_position` as a pointer to `stream->cursor_position` before updating, so reasoning about prior state is delicate.
- Writeback removal compaction only increments `j` inside the `wb_enabled` branch after optional copy; disabled entries are dropped, and malformed `num_wb_info` is guarded only by max checks.
- Flickerless refresh interpolation uses integer slopes and can divide by zero if luminance slope collapses in `dc_stream_get_refresh_hz_linear_interpolation`.
- 3DLUT ownership is pool-global and not internally locked.

## Test and Build Signals

Build coverage should include cursor offload and non-offload configurations, DMUB-enabled builds, and FP/DML callback users. Runtime signals include stream creation from EDID sinks, stream copy during atomic checks, cursor updates over single-pipe, ODM, and MPO topologies, writeback enable/update/remove, HDR/dynamic metadata updates, scanout/vblank queries, and flickerless refresh calculations with valid and invalid luminance tables. Failure signatures include cursor artifacts, failed bandwidth updates after writeback changes, missing dynamic metadata, wrong stream status lookup, 3DLUT leaks, and arithmetic faults in refresh interpolation.
