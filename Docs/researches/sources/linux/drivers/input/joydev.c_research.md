# Research: sources/linux/drivers/input/joydev.c

## Purpose

`joydev.c` implements the legacy joystick character-device interface `/dev/input/js*`. It translates input-core events into `struct js_event` records, provides old 0.x joystick compatibility reads and ioctls, applies axis correction, and filters devices that should not expose the joystick ABI.

## Important APIs/Data Structures

- `struct joydev` owns an `input_handle`, character device, wait queue, client list, correction tables, axis/button maps, cached abs values, and liveness/open state.
- `struct joydev_client` owns a fixed circular event buffer, startup event cursor, fasync state, and list node.
- `joydev_fops` exposes read, poll, open, release, ioctl, optional compat ioctl, and fasync.
- `joydev_handler` matches joystick-like input devices using `joydev_ids` plus `joydev_match()`.
- `joydev_blacklist` and `joydev_dev_is_absolute_mouse()` prevent touchscreens, tablets, accelerometers on composite controllers, and absolute mice from appearing as joysticks.

## Control Flow

Module init registers the input handler. On a matching device, `joydev_connect()` reserves a minor, allocates state, builds axis and button maps, initializes correction parameters from abs min/max/flat/fuzz, registers the input handle, and publishes a `js%d` character device.

When opened, a client is attached and the underlying input device is opened on first user. Events enter through `joydev_event()`. Key events become `JS_EVENT_BUTTON`; absolute events are corrected, deduplicated, cached, and become `JS_EVENT_AXIS`. Each open client receives queued events and async notification. Reads first emit startup `JS_EVENT_INIT` records for current button/axis state, then buffered live events. A read sized like the old `JS_DATA_TYPE` uses the compatibility path.

Ioctls expose version, axis/button counts and maps, correction tables, device name, and old calibration fields.

## Dependencies

The file depends on the input core, joystick UAPI headers, character-device infrastructure, RCU, wait queues, fasync, `uaccess`, and the input minor allocator.

## Integration Points

Legacy joystick applications consume `/dev/input/js*`. Modern input drivers do not call joydev directly; they expose capabilities and let the handler match. Evdev can coexist for the same device, while joydev presents a simplified axis/button ABI.

## Risks

The ABI is lossy compared with evdev: only mapped axes/buttons and corrected values are exposed. Device classification is heuristic, so unusual hardware can be incorrectly included or excluded. Startup events share the client buffer flow and can be reset by old-interface reads. Axis correction depends on sane abs ranges; zero-width ranges disable correction.

## Test/Build Signals

Build signals include `CONFIG_INPUT_JOYDEV` compiling the module. Runtime signals include `/dev/input/js*` nodes for joystick-like devices, `JSIOCGVERSION`/`JSIOCGAXES`/`JSIOCGBUTTONS` working, startup events on first read, no nodes for blacklisted absolute mice or touch devices, and clean hangup on disconnect.
