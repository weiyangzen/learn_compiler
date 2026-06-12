# Research: sources/linux/drivers/media/v4l2-core/v4l2-async.c

## Purpose

This file implements the V4L2 asynchronous subdevice registration framework. It lets bridge devices and subdevices register notifiers with expected async connections, matches independently probed subdevices by I2C identity or firmware node, binds them into V4L2 devices, handles nested notifier trees, and exposes pending matches through debugfs.

## Important APIs/Data Structures

- Global `subdev_list` stores unmatched `struct v4l2_subdev` instances, `notifier_list` stores registered `struct v4l2_async_notifier` instances, and `list_lock` serializes both.
- Matching supports `V4L2_ASYNC_MATCH_TYPE_I2C` and `V4L2_ASYNC_MATCH_TYPE_FWNODE` through `match_i2c()` and `match_fwnode()`.
- Notifier lifecycle APIs include `v4l2_async_nf_init()`, `v4l2_async_subdev_nf_init()`, `v4l2_async_nf_register()`, `v4l2_async_nf_unregister()`, and `v4l2_async_nf_cleanup()`.
- Connection creation APIs include `__v4l2_async_nf_add_fwnode()`, `__v4l2_async_nf_add_fwnode_remote()`, and `__v4l2_async_nf_add_i2c()`.
- Subdevice APIs include `v4l2_async_subdev_endpoint_add()`, `v4l2_async_connection_unique()`, `__v4l2_async_register_subdev()`, and `v4l2_async_unregister_subdev()`.
- Notifier callbacks are invoked through wrappers for `bound`, `unbind`, `complete`, and `destroy`.

## Control Flow

- A bridge initializes a root notifier with a `v4l2_device`, adds expected async connections, and registers it. A subdevice can initialize its own notifier with a parent `v4l2_subdev`.
- Registering a notifier validates that no duplicate match descriptor exists in the notifier or other notifiers, tries all currently waiting subdevices, attempts completion, and then records the notifier globally.
- Registering a subdevice assigns its device fwnode if needed, rejects endpoint fwnodes as primary subdevice fwnodes, then scans all notifiers for matches. Matching subdevices are registered into the root `v4l2_device`, callback-bound, linked to the connection, and moved from waiting to done lists.
- If a matched subdevice owns a child notifier, `v4l2_async_nf_try_subdev_notifier()` attaches it to the parent and recursively attempts its matches.
- Completion walks to the root notifier and only calls the root `complete` callback when every waiting list in the notifier tree is empty and the root has a `v4l2_device`.
- Unregistering a notifier recursively unbinds all done subdevices back to waiting lists and removes the notifier entry. Cleanup destroys waiting connections, drops fwnode references, and frees connection memory.
- Debugfs initialization creates `v4l2-async/pending_async_subdevices`, which prints waiting I2C and fwnode matches for each notifier.

## Dependencies

- V4L2 device and subdevice registration helpers, including `__v4l2_device_register_subdev()` and `v4l2_device_unregister_subdev()`.
- Firmware-node graph APIs for endpoint and remote-endpoint matching.
- I2C support guarded by `IS_ENABLED(CONFIG_I2C)`.
- Optional media-controller support for ancillary links between sensors and lens/flash entities.
- debugfs and seq_file for pending-subdevice diagnostics.

## Integration Points

- Camera bridge drivers use root notifiers to wait for sensors, lenses, flashes, and other subdevices described in firmware.
- Sensor or subdevice drivers call async subdevice registration to become available before or after the bridge registers its notifier.
- Subdevice notifiers enable hierarchical pipelines where a matched subdevice can declare its own dependencies.
- Media-controller ancillary link creation connects lens/flash entities to sensor subdevices when registered through a subdevice notifier.
- Debugfs gives driver authors visibility into unresolved async dependencies during probe ordering and firmware-description debugging.

## Risks

- All list manipulation relies on `list_lock`; callbacks invoked while matching must not create deadlocks with driver locks.
- Duplicate match detection spans all notifiers. Missing validation would allow one subdevice to bind ambiguously to multiple connections.
- Fwnode reference ownership is explicit: added fwnode matches take references and cleanup must put them exactly once.
- Registering a subdevice can mutate notifier lists and subdevice lists while iterating, so the code restarts scans after successful matches. Removing that restart would risk skipped entries or invalid iteration.
- Error unwind must undo bound subdevices and child notifier bindings in the right order to avoid registered subdevs without matching async state.

## Test/Build Signals

- Build signal: `CONFIG_V4L2_ASYNC` builds this file and must compile with and without I2C or media-controller support.
- Runtime signal: successful camera pipeline probe should show notifier `bound` callbacks followed by a root `complete` callback only after all dependencies are bound.
- Debug signal: unresolved dependencies should appear in `debugfs` under `v4l2-async/pending_async_subdevices`.
- Failure signal: duplicate async matches should return `-EEXIST`, invalid match types should return `-EINVAL`, and endpoint fwnodes passed as subdevice primary fwnodes should be rejected.
