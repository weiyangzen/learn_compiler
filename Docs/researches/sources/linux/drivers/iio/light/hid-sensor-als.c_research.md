# Research: sources/linux/drivers/iio/light/hid-sensor-als.c

## Purpose
`hid-sensor-als.c` maps HID sensor-hub ambient-light reports into IIO. It can expose illuminance/intensity, colour temperature, chromaticity X/Y, and a timestamp channel depending on the HID report descriptor.

## Important APIs/Data Structures
`struct als_state` contains HID callbacks, common HID sensor attributes, per-usage attribute metadata, dynamic channel array, scan storage, scale/offset data, timestamp, and available scan mask. `als_usage_ids` maps scan indexes to HID usages; `als_channels` provides template IIO channel specs. `als_info` wires raw reads and writes to HID sensor helper functions.

## Control Flow
Probe parses common HID attributes, calls `als_parse_report()` to discover present usages and build channels, appends a timestamp channel, sets scan masks, initializes the HID trigger, registers the IIO device, and registers sensor-hub callbacks. Direct raw reads power the HID sensor, fetch the relevant usage/report through `sensor_hub_input_attr_get_raw_value()`, then power it down. Scale, offset, sample frequency, and hysteresis are read from common HID metadata/helpers. Callback capture stores samples in `scan`; `als_proc_event()` pushes the complete scan with either converted HID timestamp or current IIO time.

## Dependencies
The driver depends on HID sensor hub APIs, the shared HID sensor trigger/common helpers, platform devices named for HID usages, IIO buffer support, and `MODULE_IMPORT_NS("IIO_HID")`.

## Integration Points
Platform IDs include `HID-SENSOR-200041` and `HID-SENSOR-LISS-0041`. Userspace sees only channels actually present in the descriptor, with writable sample frequency and hysteresis controls supplied by the HID common layer.

## Risks
Illuminance and intensity both use `HID_USAGE_SENSOR_LIGHT_ILLUM`, so descriptor handling intentionally duplicates one HID value into two IIO channel concepts. Raw sample extraction casts `raw_data` directly to `u32`/`s64`, so alignment and report length assumptions follow the HID hub contract. Dynamic channel construction must keep scan-mask bits aligned with channel indexes.

## Test/Build Signals
Build with HID sensor hub and IIO HID trigger support. Runtime tests should use descriptors with subsets of ALS usages, read each exposed raw channel, write sample frequency and hysteresis, enable buffered capture, verify timestamp conversion, and remove callbacks/trigger cleanly.
