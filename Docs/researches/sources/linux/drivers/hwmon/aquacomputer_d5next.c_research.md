# Research: sources/linux/drivers/hwmon/aquacomputer_d5next.c

## Purpose
- Implements a HID hwmon driver for multiple Aquacomputer USB devices, including D5 Next, Aquaero, Farbwerk, Octo, Quadro, High Flow, Leakshield, Aquastream, Poweradjust, and related products.
- Converts device-specific HID status/control reports into hwmon temperature, fan, PWM, voltage, current, power, flow, pressure, and metadata attributes.
- Supports both interrupt/status-report devices and legacy devices that require explicit feature-report reads.

## Important APIs/Data Structures
- `enum kinds` and `aqc_device_names[]` classify supported product IDs into internal device kinds.
- `struct aqc_data` is the central state: HID device, hwmon/debugfs handles, report IDs and buffer, checksum positions, per-device offsets/counts, labels, cached sensor values, firmware/serial data, and update timestamp.
- Per-product offset constants define status and control report layouts for fan structures, temperature starts, virtual sensors, flow sensors, power cycles, and PWM controls.
- `aqc_raw_event()` parses normal status reports and fills cached arrays; `aqc_legacy_read()` manually fetches and parses legacy feature reports.
- `aqc_read()`, `aqc_read_string()`, `aqc_write()`, and `aqc_is_visible()` implement the hwmon operation surface with many product-specific visibility cases.
- `aqc_get_ctrl_data()`, `aqc_set_ctrl_vals()`, and `aqc_send_ctrl_data()` read/modify/write control reports, including CRC-16/USB checksum updates for non-Aquaero devices.

## Control Flow
- HID matching calls `aqc_probe()`, which allocates state, parses and starts the HID device, opens it, selects a product-specific configuration block, allocates the report buffer, registers hwmon, and creates debugfs metadata files.
- For devices with live HID status reports, `aqc_raw_event()` decodes serial/firmware, physical and virtual temperatures, fan structures, flow sensors, power cycles, and special product fields when report ID `0x01` arrives.
- For legacy devices, hwmon reads detect stale cache and call `aqc_legacy_read()` to request the status feature report directly.
- Writes to PWM, temperature offset, and flow-pulse settings fetch the current control report, patch one or more fields, recompute checksum if needed, send the primary control report, then send a secondary control report matching official software behavior.
- Remove tears down debugfs, unregisters hwmon, closes HID, and stops hardware.

## Dependencies
- Depends on HID core raw requests/events, hwmon info-channel APIs, debugfs, CRC16, unaligned endian access helpers, jiffies timing, and USB HID device IDs.
- Device support is keyed by Aquacomputer vendor ID `0x0c70` plus product IDs listed in `aqc_table[]`.
- Uses HID feature reports for control and some legacy sensor reads, and normal HID raw events for most current devices.

## Integration Points
- Integrates with hwmon using a single `aqc_chip_info` whose visibility callbacks tailor exposed channels to the selected product.
- Integrates with debugfs for serial number, firmware version, and power-cycle counters when offsets are available.
- Integrates with hidraw by starting hardware with `HID_CONNECT_HIDRAW`, allowing userspace access alongside kernel monitoring.
- Product-specific label tables provide stable names for hwmon string attributes.

## Risks
- The file relies on many hard-coded report offsets and sizes; any firmware layout change can silently corrupt readings or writes.
- Control writes patch entire HID reports and require correct checksum windows and secondary report sequencing.
- The cached `updated` timestamp is refreshed only by raw events or legacy reads, so devices that stop sending status reports return `-ENODATA`.
- Visibility and read paths have many special cases; channel count or label mismatches can expose invalid array indexes.

## Test/Build Signals
- Build validates HID, hwmon, debugfs, CRC16, and unaligned-access API usage.
- Runtime tests should cover probe for each product ID, live status-report parsing, legacy feature-report reads, and hwmon channel visibility.
- Write-path validation should verify PWM changes, temp offset writes, and Quadro/Octo flow pulse writes produce accepted control reports.
- Debugfs files should show sane serial, firmware, and power-cycle values where supported.
