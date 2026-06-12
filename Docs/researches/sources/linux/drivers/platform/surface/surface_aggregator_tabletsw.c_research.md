# Research: sources/linux/drivers/platform/surface/surface_aggregator_tabletsw.c

## Purpose

This file implements SSAM tablet-mode switch drivers for Surface devices. It supports KIP cover-state based tablet mode and POS posture-source based tablet mode, reports `SW_TABLET_MODE` through the input subsystem, and exposes the current interpreted posture through a read-only sysfs `state` attribute.

## Important APIs/Data Structures

- `struct ssam_tablet_sw_state` stores a posture source ID and state value.
- `struct ssam_tablet_sw_ops` abstracts state query, state-name formatting, and tablet-mode interpretation.
- `struct ssam_tablet_sw` stores the SSAM device, cached state, update work, input device, operations, and event notifier.
- `struct ssam_tablet_sw_desc` provides per-variant input names, event registration, and operation callbacks.
- KIP support uses cover states such as disconnected, closed, laptop, folded-canvas, folded-back, and book.
- POS support queries posture sources and posture values, supports cover and Surface Laptop Studio source IDs, and exposes the `tablet_mode_in_slate_state` module parameter.

## Control Flow

- Probe obtains variant match data, allocates state, queries the initial posture, allocates/registers an input switch device, registers the SSAM event notifier, creates the sysfs group, and schedules a follow-up state update to catch missed setup-time events.
- Event notifiers validate command IDs and schedule update work instead of trusting event payloads as the full state.
- Update work queries current state through the variant operation, compares against cached state, updates the cache, computes tablet mode, and reports `SW_TABLET_MODE`.
- Resume schedules update work so the switch state is refreshed after suspend.
- Remove deletes the sysfs group, unregisters the notifier, and cancels pending update work.

## Dependencies

- Uses Linux input, workqueue, module, unaligned helpers, and sysfs device attributes.
- Depends on SSAM controller/device APIs, synchronous request macros, retry helpers, event notifiers, and SSAM target categories KIP and POS.
- POS parsing depends on little-endian posture source lists and posture responses.

## Integration Points

- The registry creates SSAM devices matching KIP or POS tablet switch IDs; this driver binds via `ssam_tablet_sw_match`.
- Userspace receives tablet-mode changes through the input subsystem and can read textual posture from the device's `state` sysfs attribute.
- SSAM event registration enables sequenced posture-change notifications from KIP or POS targets.

## Risks

- Unknown states default to tablet mode after logging a warning, which is conservative for input disabling but can surprise users.
- POS currently warns but only uses the first posture source when multiple sources are reported.
- KIP notifier only warns on short payload but still schedules a full state query; repeated malformed events could cause extra SSAM traffic.
- `tablet_mode_in_slate_state` changes behavior at runtime for Surface Laptop Studio slate posture.
- State updates are workqueue-based, so sysfs state and input switch changes can lag behind the underlying event briefly.

## Test/Build Signals

- Build signal: requires SSAM device bus, controller request helpers, and input subsystem support.
- Runtime signal: matching KIP/POS devices should register input devices named `Microsoft Surface KIP Tablet Mode Switch` or `Microsoft Surface POS Tablet Mode Switch`.
- Behavioral tests should cover initial state query, posture-change event update, resume refresh, sysfs `state`, and module parameter behavior for SLS slate posture.
- Error signals include failed posture queries, malformed POS source-list response sizes, unknown source/state warnings, and failed notifier/sysfs registration.
