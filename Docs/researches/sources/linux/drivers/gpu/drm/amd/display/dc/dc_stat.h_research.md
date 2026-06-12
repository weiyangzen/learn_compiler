# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dc_stat.h

## Purpose

`dc_stat.h` declares display-core statistics accessors for retrieving DMUB notification and data-output information from a `struct dc` instance.

## Important APIs/Data Structures

- `dc_stat_get_dmub_notification(const struct dc *dc, struct dmub_notification *notify)` fills a caller-provided DMUB notification structure.
- `dc_stat_get_dmub_dataout(const struct dc *dc, uint32_t *dataout)` returns DMUB data output words through a caller-provided pointer.
- The header forward-declares `struct dmub_notification`.

## Control Flow

The header itself is declarative. It exposes a read-only query flow from DC state or services into caller-owned output buffers for firmware notification and dataout state.

## Dependencies

It includes `os_types.h` for scalar types and relies on external definitions of `struct dc` and `struct dmub_notification`.

## Integration Points

The API is a diagnostic and firmware-observation boundary between display core and DMUB service state. Debug, telemetry, or display-manager code can call these functions without directly depending on DMUB internals.

## Risks

- The declarations do not encode output buffer validity; implementation and callers must handle nulls consistently.
- Notification and dataout semantics depend on DMUB firmware contracts not visible in this header.
- Since these are status reads, stale data or races with firmware updates are possible unless implementation serializes access.

## Test/Build Signals

Build validation requires implementations to match the prototypes and DMUB notification type. Runtime signals include successful debugfs or logging reads of notification/dataout state and stable behavior when DMUB is absent.
