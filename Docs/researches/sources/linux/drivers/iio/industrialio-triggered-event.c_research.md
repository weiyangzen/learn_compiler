# Research: sources/linux/drivers/iio/industrialio-triggered-event.c

## Purpose
- Provides a small helper layer for IIO devices that generate events through trigger poll functions.
- Allocates and frees `indio_dev->pollfunc_event` and marks the device as supporting triggered events.

## Important APIs/data structures
- `iio_triggered_event_setup()` allocates a poll function with caller-supplied top half and threaded bottom half handlers.
- `iio_triggered_event_cleanup()` clears triggered-event mode and deallocates the event poll function.
- The helper updates `indio_dev->pollfunc_event` and the `INDIO_EVENT_TRIGGERED` bit in `indio_dev->modes`.

## Control flow
- A driver calls `iio_triggered_event_setup()` after fully initializing `indio_dev` but before `iio_device_register()`.
- The setup helper calls `iio_alloc_pollfunc()` with `IRQF_ONESHOT`, a generated consumer name based on `indio_dev->name` and `iio_device_id(indio_dev)`, and the provided handlers.
- If allocation succeeds, the device mode bit `INDIO_EVENT_TRIGGERED` is set so trigger code can attach the event pollfunc when a trigger is selected.
- Cleanup clears `INDIO_EVENT_TRIGGERED` and calls `iio_dealloc_pollfunc()` for `pollfunc_event`.

## Dependencies
- Depends on IIO core device IDs, IIO trigger consumer poll-function helpers, triggered-event public declarations, interrupt handler types, module/export support, and kernel allocation performed by `iio_alloc_pollfunc()`.
- The actual trigger attachment/detachment is handled in `industrialio-trigger.c` when `current_trigger` changes.

## Integration points
- Drivers using triggered events call this before IIO device registration and the cleanup counterpart during probe failure or remove.
- `industrialio-trigger.c` checks `INDIO_EVENT_TRIGGERED` and attaches or detaches `indio_dev->pollfunc_event` to the selected trigger.
- Event payload delivery still goes through `industrialio-event.c` via driver calls to `iio_push_event()`.

## Risks
- The helper assumes `indio_dev->name` and IIO device ID are already valid enough to build a pollfunc name.
- Cleanup must be paired with successful setup; otherwise the mode bit or pollfunc pointer can be stale.
- The caller-provided handlers define the real event behavior, so this helper does not validate that the threaded handler pushes events or notifies the trigger.
- Since it must be called before registration, late setup after userspace sees the device would miss trigger consumer registration behavior.

## Test/build signals
- Build should export both helper symbols and link against trigger consumer allocation APIs.
- Driver probe tests should cover successful setup before registration, allocation failure returning `-ENOMEM`, cleanup on probe failure, and final remove cleanup.
- Integration tests should verify that selecting a trigger attaches the event pollfunc, trigger firing runs the handlers, and events can then be read from the event fd.
