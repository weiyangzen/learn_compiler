# Research: sources/linux/drivers/soundwire/slave.c

## Purpose
`slave.c` creates SoundWire slave devices and discovers them from ACPI or device tree firmware descriptions. It defines the slave device type, release behavior, SDCA pre-probe lookup hooks, duplicate ACPI unique-ID handling, OF compatible parsing, and OF node lookup helper.

## Important APIs and Data Structures
- `sdw_slave_type` defines the Linux device type and uevent callback for SoundWire slaves.
- `sdw_slave_add()` allocates, names, initializes, links, registers, and debugfs-initializes a slave device.
- `sdw_acpi_find_slaves()` scans ACPI children under a master.
- `sdw_of_find_slaves()` scans device-tree children under a master.
- `of_sdw_find_device_by_node()` locates a registered SoundWire device by OF node.
- `struct sdw_slave_id` is extracted from ACPI ADR or OF compatible/reg fields.

## Control Flow
`sdw_slave_add()` allocates a slave, copies its ID, creates a name with or without unique ID, initializes device bus/type/groups/parent/fwnode, sets initial status and completions, initializes per-port completions and lock, adds it to `bus->slaves` under `bus_lock`, performs SDCA revision/function lookup before probe, and registers the device. On register failure it removes the list node and drops the device reference.

ACPI discovery walks children of the master ACPI node. `find_slave()` checks enumeration readiness, reads ADR, applies optional bus ADR override, filters by link ID, and extracts the slave ID. Before adding a slave, `sdw_acpi_find_one()` performs an O(N^2) duplicate check: if otherwise identical devices have different unique IDs, unique ID remains significant; if the unique ID is duplicated, discovery fails for that child; if no duplicates exist, unique ID is ignored in the device name.

OF discovery iterates child nodes, parses `compatible` strings of the form `sdw<version><mfg><part><class>`, reads `reg` for link and unique IDs, filters by link ID, and adds matching slaves.

## Dependencies
This file depends on Linux ACPI and OF helpers, the SoundWire bus type, SoundWire device modalias/uevent infrastructure, sysfs groups from `sysfs_local.h`, and SDCA helper functions from `sound/sdca.h`.

## Integration Points
- Called by bus master registration/discovery paths for ACPI and DT masters.
- `sdw_slave_add()` attaches status sysfs groups; later probe/property code can add full property groups.
- Intel and Qualcomm master drivers rely on the `bus->slaves` list populated here.
- SDCA lookup before device registration enables SoundWire slave drivers to register SDCA function subdevices during probe.

## Risks
- `sdw_slave_add()` ignores the return from `dev_set_name()`; allocation failure there would surface later.
- ACPI duplicate checking is intentionally brute-force and can become expensive with many child nodes.
- OF discovery logs malformed nodes and continues, which may hide partial firmware errors.
- `sdw_slave_add()` calls `sdw_slave_debugfs_init()` after successful registration, so debugfs cleanup must be handled by device release paths elsewhere.
- The initial `dev_num` is zero and status unattached; code must not treat registration as bus enumeration completion.

## Test and Build Signals
Tests should cover ACPI ADR parsing, bus link filtering, duplicate unique-ID cases, DMI override behavior through `bus->ops->override_adr`, OF compatible/reg parsing, registration failure cleanup, and SDCA metadata availability before driver probe. Runtime signals are populated `bus->slaves`, correct device names, status sysfs files, and successful driver matching.
