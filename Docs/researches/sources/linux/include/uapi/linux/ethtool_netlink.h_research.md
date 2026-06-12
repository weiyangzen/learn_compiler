# Research: sources/linux/include/uapi/linux/ethtool_netlink.h

## Purpose
This header is the public ethtool netlink companion header. It includes the base ethtool UAPI and the generated YAML-derived netlink declarations, then adds manually maintained constants for ethtool flags, cable-test notifications, TDR reporting, and standardized Ethernet statistics groups.

## Important APIs/Data Structures
The file contains enums rather than structs. `ETHTOOL_FLAG_ALL` aggregates the currently valid common header flags. Cable-test enums define result codes, cable pairs, information sources, notification status values, TDR step/amplitude/pulse nested attributes, and grouped stats families such as `ETHTOOL_STATS_ETH_PHY`, `ETHTOOL_STATS_ETH_MAC`, `ETHTOOL_STATS_ETH_CTRL`, `ETHTOOL_STATS_RMON`, and `ETHTOOL_STATS_PHY`.

## Control Flow
There is no executable control flow. The implicit flow is netlink message parsing: userspace selects ethtool commands from the generated header, then interprets nested cable-test or statistics attributes using these enum values and each enum's `_MAX` sentinel.

## Dependencies
It depends on `linux/ethtool.h` and `linux/ethtool_netlink_generated.h`. The manual constants rely on generated command and attribute definitions being present first.

## Integration Points
The constants are consumed by ethtool netlink clients, kernel ethtool netlink handlers, network drivers reporting diagnostics, and monitoring tools that decode cable faults or standardized IEEE/RMON counters.

## Risks
These values are ABI identifiers. Reordering existing enum members would break userspace decoders. Misspelled or inconsistent units, such as millivolts or centimeters in attribute names, can cause wrong netlink payload interpretation even though compilation succeeds.

## Test/Build Signals
Build coverage comes from UAPI header inclusion and ethtool/netlink compilation. Functional validation requires netlink attribute policy tests or ethtool selftests that request cable tests and statistics and verify decoded enum values.
