# Research: sources/linux/drivers/vdpa/solidrun/snet_hwmon.c

## Purpose
This optional file registers a hwmon device for SolidRun SNET PFs and exposes DPU telemetry such as temperatures, power, current, and voltage.

## Important APIs/Data Structures
`psnet_create_hwmon` is the exported entry point. The file defines monitor register offsets, `snet_hwmon_ops`, channel descriptors in `snet_hwmon_info`, and `snet_hwmono_info`. Read handlers translate hwmon sensor type/attribute/channel triples into 64-bit BAR reads through `psnet_read64`.

## Control Flow
When PF probe sees the hwmon config flag and `CONFIG_HWMON` is enabled, it calls `psnet_create_hwmon`. The hwmon core later calls visibility, read, and read-string callbacks. Reads dispatch by sensor type and attribute to the corresponding monitor offset; unsupported combinations return `-EOPNOTSUPP`.

## Dependencies
The file depends on Linux hwmon APIs, `snet_vdpa.h`, SNET PF config offsets, and the mapped PF communication BAR.

## Integration Points
`snet_main.c` conditionally invokes `psnet_create_hwmon` during PF probe. The hwmon device stores `struct psnet` as driver data so callbacks can access the configured BAR and offsets.

## Risks
All attributes are exposed as read-only, but availability still depends on DPU firmware populating the expected offsets. The function treats hwmon registration failure as non-fatal and only warns. The names `snet_howmon_*`/`snet_hwmono_info` contain spelling inconsistencies but are internally consistent.

## Test/Build Signals
Build inclusion requires `CONFIG_HWMON`. Runtime success creates a hwmon device named `snet_<pci_name>`. Failure produces a warning but does not abort SNET probe.
