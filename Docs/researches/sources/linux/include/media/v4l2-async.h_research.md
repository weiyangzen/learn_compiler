# Research: sources/linux/include/media/v4l2-async.h

## Purpose
Defines the V4L2 asynchronous subdevice matching and notifier API used to bind sensors/subdevices to bridge drivers when probe order is independent.

## Important APIs/Data Structures
- enum v4l2_async_match_type selects I2C or fwnode matching.
- struct v4l2_async_match_desc and v4l2_async_connection describe a bridge-known connection.
- struct v4l2_async_notifier_operations provides bound, complete, unbind, and destroy callbacks.
- struct v4l2_async_notifier stores root/subdev notifier ownership and waiting/done/global lists.
- v4l2_async_nf_init/subdev_nf_init initialize notifiers.
- v4l2_async_nf_add_fwnode(), add_fwnode_remote(), and add_i2c() allocate typed connections.
- v4l2_async_nf_register/unregister/cleanup manage notifier lifecycle.
- v4l2_async_register_subdev(), register_subdev_sensor(), unregister_subdev(), endpoint_add(), and connection_unique() manage subdevice participation.

## Control Flow
Bridge drivers initialize a notifier, add expected async connections, and register it. Subdevices register independently; the core matches them by fwnode or I2C, moves connections from waiting to done, calls bound callbacks, and calls complete when the root notifier is fully bound. Cleanup releases allocated connection/fwnode resources.

## Dependencies
- linux/list.h, linux/mutex.h
- V4L2 device/subdev and fwnode types via forward declarations.

## Integration Points
- Central to media graph assembly for camera sensors, bridges, and nested subdevices.
- Sensor helper registration parses firmware interfaces and registers related async subdevices.

## Risks
- Driver-specific async structs must embed struct v4l2_async_connection as the first member for the typed macros to be valid.
- Fwnode references acquired by add helpers require notifier cleanup.
- complete only runs for the root notifier.
- Endpoint lists require v4l2_subdev_cleanup() during subdevice cleanup.

## Test/Build Signals
Build bridge and sensor drivers. Runtime tests should cover out-of-order probe, fwnode remote matching, I2C matching, nested notifier completion, unbind on device removal, and cleanup leak checks.
