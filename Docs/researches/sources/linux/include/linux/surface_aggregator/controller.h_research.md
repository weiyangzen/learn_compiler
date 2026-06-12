# Research: sources/linux/include/linux/surface_aggregator/controller.h

## Purpose
This header defines the high-level Surface System Aggregator Module controller API. It describes SAM requests, responses, synchronous request helpers, event IDs, event registries, and notifier registration used by Surface client drivers that communicate with the embedded controller through the lower Surface Serial Hub layer.

## Important APIs/Data Structures
Key data structures are `struct ssam_request`, `struct ssam_response`, `struct ssam_request_sync`, `struct ssam_request_spec`, `struct ssam_request_spec_md`, `struct ssam_event`, `struct ssam_event_registry`, `struct ssam_event_id`, `struct ssam_notifier_block`, and `struct ssam_event_notifier`. Controller lifetime and binding APIs include `ssam_get_controller()`, `ssam_client_bind()`, `ssam_client_link()`, `ssam_controller_get()`, and `ssam_controller_put()`. Request APIs include `ssam_request_write_data()`, `ssam_request_sync_alloc()`, `ssam_request_sync_submit()`, `ssam_request_sync_wait()`, `ssam_request_do_sync()`, and `ssam_request_do_sync_with_buffer()`.

## Control Flow
Callers build a `struct ssam_request`, serialize it into an `ssam_span`, submit the embedded `ssh_request`, then wait for completion. Macro families such as `SSAM_DEFINE_SYNC_REQUEST_W()` and `SSAM_DEFINE_SYNC_REQUEST_MD_WR()` generate typed wrappers that allocate a transport buffer on the stack, set response capacity, submit the request, and validate response length. Event users register an `ssam_event_notifier`; the controller enables an event through the registry, dispatches matching events by mask, and disables the event when the last non-observer unregisters.

## Dependencies
The header depends on `linux/completion.h`, `linux/device.h`, `linux/types.h`, and `linux/surface_aggregator/serial_hub.h`. It relies on SSH packet/request primitives, Linux device lifetime rules, completions, `BIT()`, and errno conventions.

## Integration Points
This is consumed by Surface Aggregator bus and device drivers, especially `device.h` client wrappers. It integrates with the serial hub protocol through `struct ssh_request`, and with the driver core through controller device references and client linking.

## Risks
The stack-buffer request macros require accurate payload sizing. Requests with `SSAM_REQUEST_UNSEQUENCED` must not expect responses. Response helpers treat unexpected length as `-EIO`. Notifier callbacks must return encoded values carefully because negative errors stop traversal. Hot-removal policy is handled in higher-level device helpers, not here.

## Test/Build Signals
Useful build signals are successful compilation of Surface Aggregator controller and client drivers with `CONFIG_SURFACE_AGGREGATOR`. Runtime signals include request completion status, response length checks, event enable/disable command results, and notifier warnings for unhandled events.
