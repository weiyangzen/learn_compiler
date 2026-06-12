# Research: sources/linux/drivers/gpu/drm/amd/display/dc/core/dc_link_enc_cfg.c

## Purpose

`dc_link_enc_cfg.c` manages Display Core DIG link encoder assignments. It tracks which stream and endpoint owns each DIG encoder, supports fixed physical mappings and flexible DPIA/USB4 mappings, preserves valid assignments across state transitions, handles MST sharing on the same link, and validates encoder assignment invariants before a new display state is committed.

## Important APIs and Data Structures

- `link_enc_cfg_init()` clears assignments, rebuilds the availability pool, and sets steady mode.
- `link_enc_cfg_copy()` copies `link_enc_cfg_ctx` between DC states.
- `link_enc_cfg_link_encs_assign()` is the main allocator for all streams in a proposed state.
- `link_enc_cfg_link_enc_unassign()` removes a stream assignment and returns an encoder to the available pool when no stream still uses it.
- `link_enc_cfg_get_link_enc()`, `link_enc_cfg_get_link_enc_used_by_link()`, `link_enc_cfg_get_link_enc_used_by_stream_current()`, `link_enc_cfg_get_next_avail_link_enc()`, `link_enc_cfg_get_stream_using_link_enc()`, and `link_enc_cfg_get_link_using_link_enc()` expose lookup behavior.
- `link_enc_cfg_is_link_enc_avail()` and `link_enc_cfg_is_transmitter_mappable()` answer resource-availability/mapping questions for other DC code.
- `link_enc_cfg_validate()` checks the assignment table against stream count, stream pointers, endpoint-to-encoder uniqueness, availability pool state, and stream `link_enc` pointers.
- `link_enc_cfg_set_transient_mode()` allows current state lookups to use transient assignments during commit when the new assignment count matches stream count.

The key state is `state->res_ctx.link_enc_cfg_ctx`, which contains `link_enc_assignments[]`, `transient_assignments[]`, `link_enc_avail[]`, and `mode`. Each `struct link_enc_assignment` stores validity, endpoint identity, engine id, and a retained stream pointer. Endpoint identity is represented by `struct display_endpoint_id`, combining `link_id` and endpoint type.

## Control Flow

Initialization calls `clear_enc_assignments()`, which releases retained stream references, clears assignment entries, and populates `link_enc_avail[]` from `dc->res_pool->link_encoders[]`.

The assignment algorithm in `link_enc_cfg_link_encs_assign()` runs in three phases. First it unassigns current DIG encoder resources, then assigns non-flexible physical endpoints to their fixed `stream->link->eng_id`. Second, for flexible endpoints in a non-current target state, it scans the previous current state and retains the old engine when the same stream/link pair is still present and the encoder is available or shareable. Third, it assigns remaining flexible endpoints. MST streams on the same link reuse an encoder found by endpoint lookup; otherwise the allocator honors a DPIA preferred engine when present and falls back to the first available DIG encoder.

Adding an assignment stores the endpoint id and engine id in the slot matching the stream index in `state->streams[]`, retains the stream, removes the engine from the availability pool, and writes `stream->link_enc`. Removing an assignment clears the matching slot, releases the retained stream, clears `stream->link_enc`, and only returns the engine to `link_enc_avail[]` when no other stream in the state still uses it.

Lookup functions choose between steady and transient assignment arrays through `get_assignment()`. This lets callers see the intended in-flight assignment mapping during transient commit windows.

## Dependencies

The file includes `link_enc_cfg.h`, `resource.h`, and `link_service.h`. It depends on Display Core state/resource structures such as `struct dc`, `struct dc_state`, `struct dc_stream_state`, `struct dc_link`, `struct link_encoder`, `struct resource_pool`, and `struct link_enc_cfg_context`. It uses stream reference management through `dc_stream_retain()` and `dc_stream_release()`, resource pool callbacks such as `link_enc_unassign`, logging through `DC_LOGGER`, and assertions through `ASSERT()`.

## Integration Points

This file integrates with DC resource validation and commit logic. Resource construction calls `link_enc_cfg_link_encs_assign()` to populate the proposed context before hardware programming. Encoder consumers call the lookup APIs to resolve a stream, link, or engine to the active link encoder, including during transient state handoff. The assignment logic understands fixed PHY endpoints, flexible DPIA endpoints, USB4 preferred engine selection, and MST stream sharing on the same link.

The allocator also updates `stream->link_enc`, so downstream link training, transmitter programming, and link service code can use the selected encoder through the stream or lookup APIs.

## Risks

- The assignment table is indexed by stream position and bounded by `MAX_PIPES`; validation loops over `MAX_PIPES` and calls `is_dig_link_enc_stream(state->streams[i])`, so callers must keep unused stream slots safely null.
- `clear_enc_assignments()` stores `(enum engine_id)i` in `link_enc_avail[]`, while other code computes array indexes as `eng_id - ENGINE_ID_DIGA`. This relies on enum values and resource-pool conventions matching the expected DIG engine numbering.
- Stream reference ownership is delicate. Missing `dc_stream_release()` on clear/remove or duplicate retains would leak; clearing a stream pointer that another assignment still needs would break MST sharing.
- Flexible endpoint assignment depends on pointer equality for previous stream retention. Equivalent but newly allocated stream objects may not retain prior engine mappings.
- The allocator asserts after validation but still returns a boolean from `link_enc_cfg_validate()`. Production behavior depends on assert configuration and callers checking logs or return values.
- Transient mode is enabled when the count of transient valid assignments equals the new stream count, not explicitly the DIG stream count. Non-DIG streams in a new state could affect whether transient mode is entered.

## Test and Build Signals

Build coverage should include AMDGPU Display Core with link encoder configuration enabled, because this file is tightly coupled to structure fields, engine enums, and callback signatures. Runtime validation should cover fixed physical outputs, flexible DPIA/USB4 outputs, hotplug/unplug, MST streams sharing one link, transitions that add/remove streams, and commits where previous flexible assignments should be retained.

Good signals include no `Invalid link encoder assignments` log, no assignment assertions, stable `stream->link_enc` pointers before link training, and correct display behavior across MST and DPIA topologies. There are no file-local tests; the main evidence is kernel build success plus display resource validation and hardware link bring-up.
