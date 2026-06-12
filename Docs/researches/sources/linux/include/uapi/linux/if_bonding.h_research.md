# Research: sources/linux/include/uapi/linux/if_bonding.h

## Purpose
This header defines the bonding driver UAPI constants and legacy query structures. It covers bonding ioctl commands, mode IDs, link and slave states, defaults, transmit hash policies, LACP state bits, and netlink extended statistics attributes.

## Important APIs and Data Structures
`BOND_*_OLD` constants define legacy private ioctls. `BOND_MODE_*`, `BOND_LINK_*`, `BOND_STATE_*`, and `BOND_XMIT_POLICY_*` name bonding behavior. `ifbond`, `ifslave`, and `ad_info` expose aggregate, slave, and 802.3ad information. Attribute enums define bonding xstats and 3ad stat identifiers.

## Control Flow
Legacy tools issue private ioctls to enslave/release devices or query bond/slave information. Newer flows use netlink/sysfs, but this header still defines modes and states used to interpret bonding configuration and statistics.

## Dependencies
It includes `<linux/if.h>`, `<linux/types.h>`, and `<linux/if_ether.h>`.

## Integration Points
The header integrates with the bonding network driver, old ifenslave-style utilities, and netlink tooling that maps numeric modes and stats to names.

## Risks
Legacy private ioctls coexist with newer configuration paths. Mode and transmit-policy values are ABI constants, so user tools must not renumber them. LACP state bits are meaningful only for 802.3ad mode.

## Test and Build Signals
Build signals include bonding tools compiling. Runtime signals include successful enslave/release/query operations where legacy ioctls are supported, correct mode/state reporting, and xstats dumps containing expected 3ad counters.
