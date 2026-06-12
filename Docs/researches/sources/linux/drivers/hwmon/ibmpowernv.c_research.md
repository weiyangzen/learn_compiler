# Research: sources/linux/drivers/hwmon/ibmpowernv.c

## Purpose

`ibmpowernv.c` exposes IBM PowerNV OPAL sensors through the hwmon subsystem. It walks the OPAL sensor device-tree nodes, translates OPAL naming and metadata into hwmon attribute names, reads values through OPAL firmware calls, and optionally exposes group enable controls for OPAL sensor groups.

## Important APIs and Data Structures

- `enum sensors` defines supported hwmon groups: fan, temperature, power input, power cap, power supply, current, and energy.
- `sensor_groups[]` stores per-type names, attribute groups, running attribute counts, and hwmon index allocation.
- `struct sensor_data` backs each sysfs attribute and stores OPAL sensor id, type, OPAL index, hwmon index, label, generated attribute name, optional group pointer, and device attribute.
- `struct sensor_group_data` stores OPAL sensor group id, enabled state, and mutex.
- `struct platform_data` aggregates attribute groups and allocated group metadata for one platform device.
- `show_sensor()` reads OPAL data with `opal_get_sensor_data_u64()` and converts temperature to millidegrees and power input to microwatts.
- `store_enable()` calls `sensor_group_enable()` to toggle OPAL sensor groups.

## Control Flow

`ibmpowernv_probe()` allocates platform data, then calls `populate_attr_groups()` to count all attributes needed from `/ibm,opal/sensors` and optional `ibm,opal-sensor-group` nodes. It allocates one attribute group per supported sensor type.

`create_device_attrs()` walks each OPAL sensor node. It determines sensor type using legacy compatible strings or newer `ibm,opal-sensor` plus `sensor-type`. It reads a sensor id from `sensor-id` or `sensor-data`, parses old-style node names such as `amb-temp#1-thrs`, assigns a hwmon index, finds any matching OPAL group, and creates the main input attribute. It may also create label, highest/lowest or threshold attributes from `label`, `sensor-data-max`, and `sensor-data-min`. For sensor groups, the first grouped sensor can also create an `enable` attribute.

Once attributes are populated, probe registers a hwmon device with `devm_hwmon_device_register_with_groups()`. All reads are direct OPAL firmware calls; there is no local value cache.

## Dependencies

- PowerNV OPAL firmware APIs: `opal_get_sensor_data_u64()` and `sensor_group_enable()`.
- Open Firmware device tree APIs for `/ibm,opal/sensors` and optional OPAL sensor group nodes.
- CPU topology helpers for converting hardware PIR values into logical CPU labels.
- hwmon group registration through dynamically generated `struct attribute_group` arrays.
- Platform driver binding through `opal-sensor` platform id and `ibm,opal-sensor` compatible data.

## Integration Points

- Converts OPAL data-tree naming into hwmon names such as `temp1_input`, `temp1_max`, `fan1_min`, `power1_input_highest`, and labels.
- Uses sensor group enable state to suppress reads with `-ENODATA` when a group is disabled.
- Labels include CPU or memory-buffer identity when `ibm,pir` or `ibm,chip-id` properties are present.
- The same code supports legacy compatible-specific sensor nodes and newer generic `ibm,opal-sensor` nodes.

## Risks

- `sensor_groups[]` contains mutable global counters and groups; repeated probes or unusual multi-device scenarios depend on those counters being in a clean state.
- Attribute counts are derived in a first pass and then consumed in a second pass; any mismatch in interpretation can overflow or underpopulate group arrays.
- Parsing legacy node names is strict about `#` and `-` separators and silently falls back to generic `input` names for newer trees.
- Group enable state is initialized from device tree and firmware calls; failures in `sensor_group_enable()` propagate to sysfs writes but can leave users seeing stale enabled state if firmware behavior changes.
- Read scaling is type-specific and minimal; adding new sensor types or OPAL units requires careful hwmon unit conversion.

## Test and Build Signals

- Build requires PowerNV/OPAL support, OF device tree APIs, platform driver support, and hwmon.
- Runtime coverage is best on PowerNV hardware with populated OPAL sensor nodes.
- Useful checks include generated attributes matching OPAL nodes, correct label decoration for CPU/core and chip sensors, OPAL read errors propagating to sysfs, group enable toggles affecting reads, and correct millidegree/microwatt scaling.
