# Research: sources/linux/drivers/hid/hid-sensor-custom.c

## Purpose

`hid-sensor-custom.c` implements the platform driver for HID custom and generic sensors exposed by the HID sensor hub. It creates per-sensor sysfs attribute groups for input/feature fields, an `enable_sensor` control, and a misc character device that streams raw input samples with timestamps to user space. It can also redirect selected known custom sensors to more specific platform device names based on HID properties and DMI data.

## Important APIs/Data Structures

- `struct hid_sensor_custom` is the per-platform-device state: hub device pointer, callback registration, dynamic field list, enable state, power/report feature fields, miscdevice, kfifo, wait queue, and optional known-sensor platform device.
- `struct hid_sensor_custom_field` stores one HID input or feature field plus generated sysfs attributes.
- `struct hid_sensor_sample` is the packed header prepended to raw sample data in the miscdevice stream.
- `enable_sensor_show/store()` expose sensor enable state and call `sensor_hub_device_open/close()` plus `set_power_report_state()`.
- `show_value()` and `store_value()` implement generated sysfs files such as `input-...-value` and `feature-...-value`.
- `hid_sensor_capture_sample()` and `hid_sensor_send_event()` are HID sensor hub callbacks for buffering samples and waking readers.
- `hid_sensor_custom_probe()` handles known-sensor redirection or registers callbacks, sysfs groups, and miscdevice.

## Control Flow

Probe allocates `struct hid_sensor_custom`, wires callback functions, and retrieves the parent `hid_sensor_hub_device` from platform data. It first tries `hid_sensor_custom_get_known()`, which reads serial/model/manufacturer feature properties and compares them with `hid_sensor_custom_known_table`; a match registers a new platform device named from the matched tag and real usage and returns without creating the generic interface. Otherwise the driver registers a hub callback for the sensor usage, creates the `enable_sensor` group, enumerates input and feature reports inside the hub collection, creates per-field sysfs groups, and registers the miscdevice.

For enabling, `enable_sensor_store()` opens the hub on the first enable, sets optional power/report state feature fields to full power/all events, and reverses that on disable. For sysfs reads, feature values are fetched synchronously with `sensor_hub_get_feature()`, while input values use `sensor_hub_input_attr_get_raw_value()`. For writes, only generated feature `value` attributes are accepted and passed to `sensor_hub_set_feature()`.

For streaming samples, the hub calls `capture_sample()` once per field and `send_event()` at report completion. The first field writes a `hid_sensor_sample` header if the FIFO has room, each field appends raw bytes, and `send_event()` resets per-report counters and wakes poll/read waiters. The miscdevice permits only one opener.

## Dependencies

The driver depends on the exported HID sensor hub API in `<linux/hid-sensor-hub.h>`, platform devices, miscdevice registration, kfifo, sysfs attribute groups, wait queues, DMI matching, string parsing, and bsearch. Its platform ID table matches `HID-SENSOR-2000e1` and `HID-SENSOR-2000e2`.

## Integration Points

This file is a client of `hid-sensor-hub.c`: it receives a `hid_sensor_hub_device`, registers `struct hid_sensor_hub_callbacks`, uses hub helpers for feature/input reads and writes, and opens/closes the underlying HID device through hub reference counting. It exposes user interfaces through sysfs on the platform device and through a dynamically named misc character device. Known custom sensors can be re-exposed as more specific platform devices for downstream drivers.

## Risks

The source contains an apparent double `mutex_unlock(&sensor_inst->mutex)` in `enable_sensor_store()`, which is a serious locking/build-or-runtime risk depending on the exact tree state. Generated attribute names are parsed with `sscanf()` and fixed-size buffers, so naming format changes could break reads/writes. The FIFO is small and drops the rest of a sample if there is insufficient room for the header or data. `krealloc()` failure frees the whole `fields` array before returning, which makes error cleanup sensitive. Feature value reads cast byte buffers to integer widths directly, so alignment and endian assumptions matter. Known-sensor matching depends on optional HID string properties and DMI matches.

## Test/Build Signals

Build signals include successful compilation of the platform driver and resolution of all HID sensor hub exported symbols. Runtime signals include platform devices matching the ID table, `enable_sensor` toggling hub open/close and power/report feature states, generated sysfs attributes showing names/units/min/max/value, one-reader miscdevice semantics with poll/read wakeups, valid raw sample headers and payload lengths, and known Intel/Lenovo custom sensors being redirected to their specific `HID-SENSOR-...` platform device names.
