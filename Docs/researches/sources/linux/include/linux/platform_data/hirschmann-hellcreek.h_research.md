# Research: sources/linux/include/linux/platform_data/hirschmann-hellcreek.h

## Purpose
This header defines platform data for Hirschmann Hellcreek TSN switches. It conveys switch identity, port count, speed configuration, and TSN feature support.

## Important APIs/data structures
- `struct hellcreek_platform_data` contains switch name, port count, 100/1000 Mbit selection, Qbv support on front ports and CPU port, Qbu support on front ports, and a module ID.

## Control flow
Platform code supplies this structure before the Hellcreek switch driver probes. The driver uses it to size ports, name the switch, configure link-speed assumptions, and expose or disable TSN features.

## Dependencies
The header includes `<linux/types.h>` for `u16` and basic kernel types.

## Integration points
Platform setup, the Hellcreek switch/DSA driver, TSN scheduling features, and module identification integrate through this pdata.

## Risks
Feature flags are integer booleans rather than typed booleans, so platform data must use consistent zero/nonzero values. Wrong speed or port count can misconfigure the switch topology.

## Test/build signals
Build signals include Hellcreek driver inclusion. Runtime validation should confirm port enumeration, module ID reporting, expected link speed, and Qbv/Qbu feature exposure matching hardware.
