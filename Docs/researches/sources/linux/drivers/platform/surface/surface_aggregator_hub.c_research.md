# Research: sources/linux/drivers/platform/surface/surface_aggregator_hub.c

## Purpose

This file implements SSAM subsystem hub drivers for attachable Surface subsystems such as the keyboard cover interface (KIP) and Surface Book base (BAS). It detects connection state changes, registers child SSAM devices when connected, and hot-removes children when disconnected.

## Important APIs/Data Structures

- `enum ssam_hub_state` tracks uninitialized, connected, and disconnected states.
- `enum ssam_hub_flags` contains `SSAM_HUB_HOT_REMOVED` to handle disconnect/reconnect races.
- `struct ssam_hub` stores the SSAM device, current state, delayed update work, connect delay, notifier, and query operation.
- `struct ssam_hub_desc` describes the event registration, notification callback, state query callback, and connect delay for a hub variant.
- Hub variants are `base_hub` for BAS and `kip_hub` for KIP.

## Control Flow

- Probe obtains match data, allocates hub state, configures the event notifier with high priority, initializes delayed work, registers the notifier, and schedules an initial state update.
- Notification callbacks validate event command IDs and payload length, then call `ssam_hub_update()` with the connected flag from event data.
- Disconnect updates mark existing child SSAM devices hot-removed before scheduling immediate removal work. Connect updates are delayed to let firmware/device state settle.
- Update work queries current state, handles the hot-removed reconnect race, compares against the previous state, and either registers child clients or removes existing child devices.
- Resume schedules an immediate state update.
- Remove unregisters the notifier, cancels update work, and removes hub child clients.

## Dependencies

- Uses Linux workqueue, module, kernel, limits, and types APIs.
- Depends on SSAM device APIs for match data, notifier registration, child registration/removal, hot-remove marking, and synchronous request helpers.
- Uses SSAM target categories BAS and KIP plus event command IDs for connection changes.

## Integration Points

- The platform registry creates virtual hub SSAM devices that bind to this driver.
- Child SSAM devices under a hub are registered by `ssam_device_register_clients()` and removed by `ssam_remove_clients()`.
- BAS connection events are observed without marking handled so a detachment-system driver can also consume them; KIP connection events are handled here.

## Risks

- Connection delays are empirical; too short a delay can instantiate child devices before firmware is ready, while too long delays user-visible device availability.
- The hot-remove flag logic handles missed disconnects but can schedule an extra delayed update.
- State query failures abort updates, potentially leaving child devices stale.
- BAS state maps any non-tablet opmode to connected, so unknown modes are treated as base-present.

## Test/Build Signals

- Build signal: requires SSAM device bus and sync request macros.
- Runtime signal: KIP/BAS virtual hub devices should bind and create/remove child devices on connection changes.
- Resume tests should re-query state and reconcile children.
- Logs should show state query failures or child update failures; normal connect/disconnect should not leave hot-removed child devices active.
