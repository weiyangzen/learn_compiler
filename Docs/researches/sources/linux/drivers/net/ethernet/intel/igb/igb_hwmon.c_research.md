# Research: sources/linux/drivers/net/ethernet/intel/igb/igb_hwmon.c

## Purpose

`igb_hwmon.c` implements optional hardware-monitoring sysfs support for igb devices with thermal sensors. Under `CONFIG_IGB_HWMON`, it registers an I2C client and an hwmon device exposing per-sensor labels, current temperature, caution threshold, and maximum operating threshold.

## Important APIs/Data Structures

- Static I2C device descriptor `i350_sensor_info` names the thermal sensor client as `i350bb` at address `0x7c`.
- Sysfs show callbacks: `igb_hwmon_show_location`, `igb_hwmon_show_temp`, `igb_hwmon_show_cautionthresh`, and `igb_hwmon_show_maxopthresh`.
- Attribute creation helper `igb_add_hwmon_attr` populates `struct hwmon_attr` entries inside `adapter->igb_hwmon_buff`.
- Public lifecycle functions: `igb_sysfs_init` and `igb_sysfs_exit`.
- Uses `struct hwmon_buff` and `struct hwmon_attr` declared in `igb.h` when hwmon support is enabled.

## Control Flow

- `igb_sysfs_init` exits early if thermal sensor threshold initialization is unsupported or reports no sensors.
- It allocates an adapter-owned `hwmon_buff` with `devm_kzalloc`, walks `E1000_MAX_SENSORS`, skips sensors with zero location, and adds four read-only sysfs attributes per valid sensor.
- It creates an I2C client on `adapter->i2c_adap`, sets up an attribute group, and registers the hwmon device with `devm_hwmon_device_register_with_groups`.
- Temperature reads call `hw->mac.ops.get_thermal_sensor_data` before returning `sensor->temp * 1000`, exposing millidegrees as hwmon expects.
- Exit calls `igb_sysfs_del_adapter`, which is currently empty in the visible source, relying mostly on devm-managed cleanup.

## Dependencies

- Includes `igb.h`, `e1000_82575.h`, and `e1000_hw.h`, plus Linux module/types/sysfs/kobject/device/netdevice/hwmon/PCI headers.
- Compiled only under `CONFIG_IGB_HWMON`.
- Depends on MAC thermal callbacks: `init_thermal_sensor_thresh` and `get_thermal_sensor_data`.
- Depends on initialized `adapter->pdev`, `adapter->i2c_adap`, and `adapter->hw.mac.thermal_sensor_data`.

## Integration Points

- Main driver probe/remove paths call `igb_sysfs_init` and `igb_sysfs_exit` when hwmon is configured.
- Hardware-family code supplies thermal sensor thresholds and live temperature through MAC ops.
- Linux hwmon/sysfs exposes generated files such as `tempN_label`, `tempN_input`, `tempN_max`, and `tempN_crit`.
- The I2C adapter/client state is stored in `struct igb_adapter`, shared with SFP/I2C-related driver features.

## Risks

- `igb_sysfs_del_adapter` is empty; if any non-devm resource is added later, exit must be updated.
- Attribute names are stored in fixed `char name[12]`; current names fit, but larger sensor indexes or naming changes could overflow if not kept with `snprintf`.
- Sensor presence is inferred from nonzero location; hardware returning location zero for a valid sensor would suppress attributes.
- Show callbacks use `sprintf`; generated strings are small, but `sysfs_emit` would be the modern safer pattern.
- I2C client registration failure aborts hwmon setup, and the current code does not explicitly unregister a successfully created client in the shown empty cleanup path.

## Test/Build Signals

- Build with `CONFIG_IGB_HWMON=y` or `m` verifies the conditional structures and function prototypes match `igb.h`.
- Runtime signals include successful creation of `/sys/class/hwmon/...` entries, correct millidegree values, threshold files, and clean driver unload/reload.
- Hardware coverage should include devices with no thermal callback, callbacks reporting no sensors, and devices with multiple valid thermal sensors.
