# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dc_stream_priv.h

## Purpose

`dc_stream_priv.h` declares private stream construction, destruction, stream-id assignment, and flickerless refresh-rate range helpers used inside display core.

## Important APIs/Data Structures

- `dc_stream_construct()` initializes a `dc_stream_state` for a sink.
- `dc_stream_destruct()` tears down internal stream resources.
- `dc_stream_assign_stream_id()` assigns a stream identifier.
- `dc_stream_calculate_max_flickerless_refresh_rate()` and `dc_stream_calculate_min_flickerless_refresh_rate()` compute refresh-rate bounds from timing and policy.
- `dc_stream_is_refresh_rate_range_flickerless()` tests whether a min/max range is acceptable without visible flicker.

## Control Flow

Internal stream allocation calls construct and assigns an ID. Release paths call destruct. Refresh-rate helpers are used when evaluating DRR or panel refresh ranges, comparing requested ranges against stream timing and flickerless constraints.

## Dependencies

The header includes `dc_types.h` and relies on `dc_stream_state`, `dc_sink`, and scalar display timing fields defined in public DC headers.

## Integration Points

These private helpers back the public stream lifecycle in `dc_stream.h` and support DRR/flickerless calculations used by stream update or validation code.

## Risks

- Stream ID assignment must remain unique enough for lookup and state pairing code.
- Flickerless range calculations are timing-sensitive and can affect power-saving or DRR behavior.
- Construct/destruct must track all fields and owned resources inside `dc_stream_state`.

## Test/Build Signals

Build signals are stream implementation files including this header. Behavioral signals include stable stream IDs across commits, clean stream allocation/free cycles, and expected flickerless min/max refresh ranges for known timings.
