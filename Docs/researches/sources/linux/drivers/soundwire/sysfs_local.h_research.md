# Research: sources/linux/drivers/soundwire/sysfs_local.h

## Purpose
`sysfs_local.h` declares local SoundWire sysfs interfaces shared between slave registration and sysfs implementation files. It keeps status/property attribute group declarations private to the SoundWire core.

## Important APIs and Data Structures
- `sdw_slave_status_attr_groups` contains basic slave status attributes used at initial device registration.
- `sdw_attr_groups` contains full SoundWire slave property groups.
- `sdw_slave_sysfs_dpn_init(struct sdw_slave *slave)` declares post-probe initialization for per-DPN sysfs properties.

## Control Flow
`slave.c` attaches `sdw_slave_status_attr_groups` when creating a slave device. Other SoundWire code can later attach or initialize additional property groups through the declarations here. The header itself does not implement behavior.

## Dependencies
This header assumes `struct sdw_slave` is visible to including files and depends on Linux sysfs attribute group conventions. The definitions are in `sysfs_slave.c` and related sysfs implementation files.

## Integration Points
- Included by `slave.c` for initial status sysfs groups.
- Implemented by `sysfs_slave.c` for base, dev-property, DP0, status, and device-number attributes.
- Intended for internal core use rather than public driver API.

## Risks
- Attribute group arrays are extern declarations; mismatched definitions or missing compilation units fail at link time.
- Callers must know when only status groups are present versus when full property groups are available.
- The DPN init function is declared here but not defined in the listed file set, so its behavior must be provided elsewhere in the SoundWire sysfs code.

## Test and Build Signals
Build signal is successful resolution of the extern groups and `sdw_slave_sysfs_dpn_init()`. Runtime signal is that newly registered slave devices expose status/device-number attributes immediately and full property groups when attached by the relevant sysfs path.
