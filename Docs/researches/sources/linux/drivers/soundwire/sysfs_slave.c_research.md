# Research: sources/linux/drivers/soundwire/sysfs_slave.c

## Purpose
`sysfs_slave.c` defines sysfs attributes for SoundWire slave devices. It exposes modalias, MIPI DisCo slave properties, optional DP0 properties, and basic dynamic status/device-number attributes.

## Important APIs and Data Structures
- `sdw_attr_groups` contains the base modalias group, `dev-properties` group, and optional `dp0` group.
- `sdw_slave_status_attr_groups` contains `status` and `device_number`.
- Macro-generated show functions expose fields from `slave->prop` and `slave->prop.dp0_prop`.
- `modalias_show()` delegates to `sdw_slave_modalias()`.
- `dp0_group_visible()` and `dp0_attr_visible()` hide DP0 attributes when no DP0 properties were parsed.

## Control Flow
The file builds read-only device attributes. Top-level modalias is always available in `sdw_attr_groups`; `dev-properties` exposes static slave capability fields parsed from firmware. DP0 attributes are grouped under `dp0` and made visible only when `slave->prop.dp0_prop` exists. Status attributes use `slave->status` to print human-readable status and show `N/A` for device number while unattached.

## Dependencies
This file depends on Linux device/sysfs helpers, SoundWire core types, SoundWire modalias helpers, and property data populated by `mipi_disco.c` or controller-specific code. It defines externs declared in `sysfs_local.h`.

## Integration Points
- `slave.c` attaches `sdw_slave_status_attr_groups` during `sdw_slave_add()`.
- Other core paths can use `sdw_attr_groups` once full properties are available.
- Userspace tools can inspect firmware-derived capabilities and dynamic attachment state through these attributes.

## Risks
- Attribute show functions use `sprintf()` and trust property pointers/counts; DP0 visibility avoids null dereferences for the DP0 group only.
- `device_number_show()` returns values without a trailing newline, unlike most sysfs files.
- `status_show()` indexes `slave_status` by `slave->status`; unexpected enum values could read out of bounds.
- Static `dev-properties` can remain zero/default if firmware property parsing failed silently.

## Test and Build Signals
Runtime tests should verify modalias formatting, visibility of DP0 attributes with and without DP0 firmware nodes, status transitions from unattached to attached/alert, and device number output after enumeration. Build signal is successful linkage of the exported attribute group arrays declared in `sysfs_local.h`.
