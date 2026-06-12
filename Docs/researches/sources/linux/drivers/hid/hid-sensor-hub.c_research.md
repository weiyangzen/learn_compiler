# Research: sources/linux/drivers/hid/hid-sensor-hub.c

## Purpose

`hid-sensor-hub.c` is the core HID sensor hub driver. It parses a HID sensor hub into per-collection MFD child devices, exports helper APIs for sensor clients, dispatches raw input reports to registered callbacks, and serializes feature/input report access.

## Important APIs/Data Structures

- `struct sensor_hub_data` stores hub-level locks, callback list, generated MFD cells, client count, and open reference count.
- `struct hid_sensor_hub_callbacks_list` records one registered callback set, target usage, hub child device, and private callback context.
- Exported APIs include `sensor_hub_register_callback()`, `sensor_hub_remove_callback()`, `sensor_hub_set_feature()`, `sensor_hub_get_feature()`, `sensor_hub_input_attr_get_raw_value()`, `hid_sensor_get_usage_index()`, `sensor_hub_input_get_attribute_info()`, `sensor_hub_device_open()`, and `sensor_hub_device_close()`.
- `sensor_hub_raw_event()` is the input report dispatcher.
- `sensor_hub_probe()` creates `struct hid_sensor_hub_device` platform data and MFD cells for physical/application collections.

## Control Flow

Probe allocates hub state, parses the HID descriptor, starts hardware with `HID_CONNECT_DRIVER`, counts physical/application collections, allocates MFD cells, and walks collections. For each physical or application collection it allocates a `hid_sensor_hub_device`, sets vendor/product/usage and collection index bounds, and creates an MFD cell named `HID-SENSOR-<usage>`. After collection bounds are finalized, `mfd_add_hotplug_devices()` publishes sensor client devices.

Clients register callbacks by usage. Collection-wide callbacks for `HID_USAGE_SENSOR_COLLECTION` are inserted at the front of the list so they take precedence over individual sensor callbacks. Raw input reports skip non-input reports, walk each field, find the matching callback by physical/application usage and collection index, complete any pending synchronous read, call `capture_sample()` for each field, and call `send_event()` after the report if a callback was active.

Feature helpers find reports by ID, set or get field values under the hub mutex, issue HID `SET_REPORT` or `GET_REPORT`, and wait where needed. Synchronous input reads set `hsdev->pending`, request the input report, wait up to five seconds for `raw_event()` to complete it, decode 1/2/4-byte values, and clear pending state. Open/close wrappers reference-count `hid_hw_open()` and `hid_hw_close()`.

## Dependencies

The driver depends on HID core, MFD hotplug device creation, HID sensor ID definitions, `hid-sensor-hub.h`, locks/completions, and `hid-ids.h`. It matches any HID device in `HID_GROUP_SENSOR_HUB`.

## Integration Points

This file is the hub provider for sensor client platform drivers, including `hid-sensor-custom.c`. It creates MFD children with `hid_sensor_hub_device` platform data, exports feature/input helpers to loadable modules, forwards suspend/resume to registered clients, and owns the low-level HID device open/close lifecycle. User-visible sensor behavior mostly comes from client drivers layered on top of these callbacks.

## Risks

Callback lookup is protected by spinlocks and may call callback functions while the raw-event path holds `pdata->lock`, so callback implementations must avoid operations that would deadlock or sleep in incompatible contexts. Pending synchronous reads depend on matching attribute usage or logical usage and may time out with a zero value if no data arrives. Feature value packing assumes 32-bit HID field storage and little-endian conversion. Collection boundary construction is subtle, especially for application collection-wide fusion sensors. The report fixup is a hard-coded offset patch for one Texas Instruments/Lenovo Yoga descriptor variant.

## Test/Build Signals

Build signals include exported symbols resolving for sensor client modules and registration of `hid-sensor-hub`. Runtime signals include MFD children named by sensor usages, successful callback registration/removal, feature get/set traffic reaching devices, synchronous input reads completing through `raw_event()`, suspend/resume callbacks firing, proper open reference counting, and the Lenovo Yoga magnetic flux descriptor patch allowing sane logical minima.
