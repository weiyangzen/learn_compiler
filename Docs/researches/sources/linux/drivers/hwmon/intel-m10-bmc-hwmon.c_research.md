# Research: sources/linux/drivers/hwmon/intel-m10-bmc-hwmon.c

## Purpose

`intel-m10-bmc-hwmon.c` exposes telemetry from Intel MAX 10 BMC based FPGA boards through hwmon. It is table-driven: each supported board id provides register offsets, labels, multipliers, and hwmon channel layouts for temperature, voltage, current, and power sensors.

## Important APIs and Data Structures

- `struct m10bmc_sdata` describes one sensor channel: input, max, critical, hysteresis, min register offsets, unit multiplier, and label.
- `struct m10bmc_hwmon_board_data` maps hwmon sensor types to per-board sensor tables and points at the board's `hwmon_channel_info` layout.
- `struct m10bmc_hwmon` stores the platform device, hwmon chip info, sanitized hwmon name, parent `struct intel_m10bmc`, and selected board data.
- Static board tables cover `n3000bmc`, `d5005bmc`, `n5010bmc`, and `n6000bmc` platform ids.
- `find_sensor_data()` maps hwmon type/channel to the board table entry.
- `do_sensor_read()` reads a MAX 10 system register via `m10bmc_sys_read()`, treats `0xdeadbeef` as invalid sensor data, and applies the channel multiplier.
- `m10bmc_hwmon_read()` and `m10bmc_hwmon_read_string()` implement the hwmon callbacks.

## Control Flow

The platform bus matches a child device id such as `n3000bmc-hwmon` and stores the corresponding board-data pointer in `driver_data`. Probe retrieves the parent MAX 10 BMC object from the parent device's drvdata, allocates `struct m10bmc_hwmon`, fills a per-device `hwmon_chip_info` with the selected board's channel info and shared ops, sanitizes the platform id for the hwmon name, and registers with `devm_hwmon_device_register_with_info()`.

At read time, hwmon core supplies type, attr, and channel. The driver looks up the channel table, selects the register offset for the requested attribute, rejects missing registers with `-EOPNOTSUPP`, reads the register, handles invalid firmware sentinel values, applies multipliers, and for hysteresis attributes subtracts the hysteresis register value from the max/critical value.

Labels are returned directly from the board sensor table.

## Dependencies

- Intel MAX 10 BMC core namespace and `m10bmc_sys_read()`.
- Platform MFD-style child devices with ids matching `intel_m10bmc_hwmon_ids`.
- hwmon chip-info registration.
- Board-specific BMC firmware register maps and sentinel value conventions.

## Integration Points

- This is a child driver of the Intel MAX 10 BMC core; it does not own low-level transport.
- Supported board ids map directly to static tables and channel layouts.
- Exposes read-only hwmon attributes; `.visible = 0444` is fixed and unsupported registers return `-EOPNOTSUPP`.
- Labels describe physical FPGA board rails, QSFP modules, retimers, RDIMMs, and board temperatures depending on board data.

## Risks

- Register maps are hard-coded per board. Any firmware revision with different offsets requires table updates.
- `0xdeadbeef` is treated as invalid data for all sensors; if a real value could match this sentinel, it would be hidden as `-ENODATA`.
- Static visibility marks all declared attrs read-only, but unsupported per-channel attrs rely on missing register offsets and callback rejection.
- Hysteresis is represented as subtraction from the threshold value; incorrect firmware interpretation would produce wrong hwmon hysteresis values.
- Table/channel layout mismatches can cause reads from the wrong offset because channel indexes directly index board tables.

## Test and Build Signals

- Build requires the Intel MAX 10 BMC core namespace, platform driver support, and hwmon.
- Probe requires parent drvdata to be a valid `struct intel_m10bmc` and platform id to provide board data.
- Functional tests should cover every board id's channel count and labels, invalid sentinel handling, missing register rejection, multiplier scaling, hysteresis subtraction, and sanitized hwmon names.
