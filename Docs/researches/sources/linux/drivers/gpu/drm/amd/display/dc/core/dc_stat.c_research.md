# Research: sources/linux/drivers/gpu/drm/amd/display/dc/core/dc_stat.c

## Purpose

`dc_stat.c` provides lock-light display-core STAT APIs for retrieving DMUB notifications and GPINT dataout values. The file is explicitly scoped for callers that do not acquire DAL/DC locks, so it avoids normal mutable DC state except for data dedicated to these notification/stat paths.

## Important APIs and Data Structures

- `dc_stat_get_dmub_notification(const struct dc *dc, struct dmub_notification *notify)` fetches the next DMUB notification and normalizes selected notification instances into DC link indexes.
- `dc_stat_get_dmub_dataout(const struct dc *dc, uint32_t *dataout)` fetches DMUB GPINT dataout.
- Key structures are `struct dc`, `struct dmub_srv`, `struct dmub_notification`, and `struct dc_dmub_srv`.
- Important notification types include `DMUB_NOTIFICATION_HPD`, `DMUB_NOTIFICATION_HPD_IRQ`, `DMUB_NOTIFICATION_AUX_REPLY`, `DMUB_NOTIFICATION_DPIA_NOTIFICATION`, and `DMUB_NOTIFICATION_SET_CONFIG_REPLY`.

## Control Flow

Notification retrieval obtains `dc->ctx->dmub_srv->dmub`, calls `dmub_srv_stat_get_notification`, and asserts `DMUB_STATUS_OK`. For HPD, HPD IRQ, AUX reply, DPIA notification, and set-config reply notifications, it converts `notify->instance` from a DPIA port index to a DC link index through `get_link_index_from_dpia_port_index`.

Dataout retrieval follows the same pattern: get the DMUB service pointer, call `dmub_srv_get_gpint_dataout`, and assert success.

## Dependencies

The file includes `dc/dc_stat.h`, `dmub/dmub_srv_stat.h`, and `dc_dmub_srv.h`. It depends on DMUB service functions, the DC context's DMUB service pointer, `enum dmub_status`, notification type definitions, and `ASSERT`.

## Integration Points

These APIs are called from paths that need DMUB event/status information without taking display locks. The DPIA conversion integrates low-level DMUB instance numbering with display-core link numbering, which is important for HPD, AUX, and USB4/DPIA-related event routing.

## Risks

- The functions assume `dc`, `dc->ctx`, `dc->ctx->dmub_srv`, and the nested `dmub` pointer are valid.
- `ASSERT(status == DMUB_STATUS_OK)` catches failures in debug builds but the code does not otherwise recover or return status.
- The lockless contract means future modifications must not touch ordinary mutable DC state.
- Incorrect DPIA-instance conversion would route hotplug/AUX replies to the wrong link.

## Test and Build Signals

Compilation requires DMUB stat headers and notification enum definitions to match. Runtime validation should watch HPD, HPD IRQ, AUX reply, DPIA, and set-config reply events on systems using DMUB and DPIA. Useful signals are assertion failures from DMUB status calls, missing hotplug events, AUX reply routing errors, or mismatched `notify->link_index` values.
