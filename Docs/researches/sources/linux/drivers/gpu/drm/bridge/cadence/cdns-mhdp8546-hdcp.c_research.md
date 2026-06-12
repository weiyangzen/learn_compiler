# Research: sources/linux/drivers/gpu/drm/bridge/cadence/cdns-mhdp8546-hdcp.c

## Purpose

This file implements HDCP authentication support for the Cadence MHDP8546 DisplayPort bridge. It uses the secure mailbox register block to communicate with firmware, negotiates HDCP 2.2 or 1.4 based on content type, updates DRM content-protection state, and periodically checks link health.

## Important APIs/Data Structures

- Secure mailbox helpers read/write byte streams through `mhdp->sapb_regs` and require `mhdp->mbox_mutex`.
- `cdns_mhdp_hdcp_get_status()` reads the firmware HDCP port status and decodes errors with `GET_HDCP_PORT_STS_LAST_ERR`.
- Authentication helpers include receiver-ID validation, KM-stored query/response, configuration, status check, HDCP 2.2 auth, and HDCP 1.4 fallback.
- Public entry points are `cdns_mhdp_hdcp_enable()`, `cdns_mhdp_hdcp_disable()`, and `cdns_mhdp_hdcp_init()`.
- Work items in `struct cdns_mhdp_hdcp` handle periodic link checks and connector property updates.

## Control Flow

- `cdns_mhdp_hdcp_init()` initializes the delayed link-check work, property work, and HDCP mutex.
- Core atomic enable calls `cdns_mhdp_hdcp_enable()` when the connector requests content protection. This authenticates under `hdcp.mutex`, records content type, sets content protection to enabled, schedules a property update, and starts periodic checks.
- `_cdns_mhdp_hdcp_enable()` tries HDCP 2.2 for type 0 or type 1 content and falls back to HDCP 1.4 only for type 0, retrying up to three times.
- Authentication configures the firmware, waits for software events through `cdns_mhdp_wait_for_sw_event()`, validates receivers, handles KM storage responses for HDCP 2.2, and checks final authenticated status.
- `cdns_mhdp_hdcp_check_work()` periodically checks the link; on failure it disables and re-enables authentication or marks content protection desired.
- `cdns_mhdp_hdcp_disable()` marks protection undesired, updates connector state, disables firmware HDCP, unlocks, and cancels delayed checks.

## Dependencies

- Shared MHDP core structures, SAPB registers, mailbox constants, and `cdns_mhdp_wait_for_sw_event()` from `cdns-mhdp8546-core.h`.
- DRM HDCP helper definitions for connector content-protection and content-type values.
- Linux MMIO polling, unaligned big-endian helpers, mutexes, delayed work, and workqueues.

## Integration Points

- The core probe enables HDCP only when the SAPB MMIO resource maps successfully.
- Core atomic enable/disable invokes HDCP enable/disable around bridge activation and link teardown.
- The connector state is updated asynchronously through `prop_work`.
- Firmware HDCP events are delivered by the core IRQ handler through `mhdp->sw_events` and `sw_events_wq`.

## Risks

- The secure mailbox and regular DP mailbox share the same `mbox_mutex` discipline; missing locks can interleave firmware messages.
- Several helper paths return `-1` instead of conventional errno, so callers should not assume specific kernel error codes.
- `prop_work` mutates connector state under DRM modeset locking but assumes `mhdp->connector` remains valid.
- Event waits depend on IRQ delivery and correct clearing of `mhdp->sw_events`; stale bits can cause false progress.
- HDCP 1.4 fallback is limited to content type 0, so content type 1 failures remain HDCP 2.2-only.

## Test/Build Signals

- Build coverage requires the HDCP file to compile against the MHDP core header and DRM HDCP helpers.
- Runtime success is visible through connector `content_protection` reaching `ENABLED`.
- Negative tests should cover missing SAPB resource, failed firmware events, receiver validation failure, status error bits, and link re-authentication.
- Periodic check behavior can be observed by forcing HDCP status loss and confirming property updates back to `DESIRED`.
