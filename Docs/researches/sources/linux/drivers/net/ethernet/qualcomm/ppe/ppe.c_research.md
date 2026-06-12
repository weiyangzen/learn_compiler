# Research: sources/linux/drivers/net/ethernet/qualcomm/ppe/ppe.c

## Purpose
This file is the platform driver for Qualcomm IPQ9574 PPE. It maps the PPE register space, creates a regmap with allowed access ranges, initializes interconnect bandwidth and clocks, resets the hardware, applies hardware configuration, and exposes debugfs counters.

## Important APIs/Data Structures
- `struct ppe_device` from `ppe.h` is allocated with a flexible `icc_paths` array.
- `qcom_ppe_probe()` is the platform probe path.
- `ppe_clock_init_and_reset()` configures interconnect bandwidth, clock rate, bulk-enabled clocks, and reset control.
- `qcom_ppe_remove()` tears down debugfs.
- `ppe_readable_ranges`, `ppe_reg_table`, and `regmap_config_ipq9574` constrain regmap reads/writes to known PPE register windows.
- `ppe_icc_data` defines interconnect path names and default bandwidths.

## Control Flow
Probe allocates `ppe_device`, maps BAR 0, initializes an MMIO regmap, fills core fields such as clock rate, port count, and ICC path count, initializes clocks/interconnect/reset, calls `ppe_hw_config()`, creates debugfs files, and stores driver data. Remove retrieves the device and calls `ppe_debugfs_teardown()`.

## Dependencies
The file depends on Linux platform-device, regmap, clock, reset, interconnect, OF, and module APIs. It calls `ppe_hw_config()` from `ppe_config.c` and debugfs setup/teardown from `ppe_debugfs.c`.

## Integration Points
The driver matches DT compatible `qcom,ipq9574-ppe` and registers as platform driver `qcom_ppe`. Its regmap is shared with config and debugfs helpers through `struct ppe_device`.

## Risks
Regmap range coverage must include every register used by config/debugfs or accesses will fail. ICC bandwidth defaults derive from the PPE clock rate for paths with zero entries, so wrong rate selection can underconfigure fabric bandwidth. Reset timing is fixed at 10 ms. Probe failure after clocks/interconnect setup relies on devm cleanup, while debugfs is explicitly removed only after successful setup.

## Test/Build Signals
Build with `CONFIG_QCOM_PPE`. Runtime signals include successful platform probe, no `dev_err_probe()` messages for ioremap/regmap/clock/config, hardware reset deassertion, and debugfs entries appearing under the PPE device root.
