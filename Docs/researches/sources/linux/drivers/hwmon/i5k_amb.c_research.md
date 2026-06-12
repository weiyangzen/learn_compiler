# Research: sources/linux/drivers/hwmon/i5k_amb.c

## Purpose

This driver exposes FB-DIMM Advanced Memory Buffer temperature sensors on Intel 5000-series chipsets. It discovers present AMBs, maps chipset MMIO configuration space, and creates per-DIMM temperature, threshold, alarm, and label sysfs attributes.

## Important APIs/Data Structures

- `struct i5k_amb_data` stores the hwmon device, AMB MMIO base/length, channel presence bitmaps, mapped MMIO pointer, dynamic sysfs attributes, and attribute count.
- `struct i5k_device_attribute` combines a `sensor_device_attribute` with storage for a generated attribute name.
- Address helpers compute per-AMB offsets for current temperature, min/mid/max thresholds, and status registers.
- `chipset_ids` maps Intel 5000/5400 error-device IDs to corresponding FBD controller IDs.

## Control Flow

- Module init registers a platform driver and creates one platform device because the hardware is global chipset state.
- `i5k_amb_probe()` finds AMB register base/length through PCI config space, reads DIMM presence maps for channels, requests and maps the MMIO region, stores driver data, and calls `i5k_amb_hwmon_init()`.
- `i5k_amb_hwmon_init()` counts present AMBs, allocates six dynamic attributes per AMB, creates label/input/min/mid/max/alarm files, creates the `name` file, and registers a legacy hwmon device.
- Sysfs reads and writes access AMB MMIO bytes directly and scale temperature values by 500 millidegrees.
- Remove unregisters hwmon, removes all dynamic attributes, unmaps MMIO, releases the region, and frees state.

## Dependencies

- PCI config-space discovery, platform device/driver infrastructure, MMIO mapping, hwmon sysfs helpers, hweight/log2 helpers, and dynamic sysfs file creation.
- Intel chipset PCI IDs for 5000 and 5400 families.

## Integration Points

- The driver name and hwmon `name` attribute are `i5k_amb`.
- User-visible attributes are generated as `tempN_label`, `tempN_input`, `tempN_min`, `tempN_mid`, `tempN_max`, and `tempN_alarm` for each detected AMB.
- Channel/DIMM labels are derived from the AMB index: `Ch. <channel> DIMM <slot>`.
- The high-order DIMM-presence bit is ignored to avoid unsafe reads from a phantom AMB.

## Risks

- The checked-out source uses `kzalloc_obj(*data)`, which is not a standard kernel allocation helper in normal trees and is a build-risk signal for this snapshot.
- Dynamic sysfs creation has many partial-failure exits; cleanup must match `num_attrs` precisely.
- MMIO region size must be at least `AMB_CONFIG_SIZE * MAX_AMBS`; smaller regions abort probe.
- Ignoring the high-order presence bit avoids bus errors but may hide a real 16th DIMM if hardware ever exposes one safely.

## Test/Build Signals

- Build should validate allocation helper availability, PCI IDs, platform registration, and manual sysfs callbacks.
- Probe tests should cover missing PCI devices, invalid base/length reads, too-small AMB regions, busy memory regions, and ioremap failure.
- Runtime tests should verify generated attribute count for known presence maps, label formatting, temperature scaling, threshold writes, and alarm bit interpretation.
- Remove-path tests should ensure hwmon unregister, sysfs removal, unmap, region release, and memory free occur once.
