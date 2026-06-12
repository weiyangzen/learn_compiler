# Research: sources/linux/include/linux/if_fddi.h

## Purpose
This header defines the kernel statistics structure for FDDI network interfaces, pairing generic netdevice statistics with detailed Station Management and MAC/port counters from the FDDI MIB model.

## Important APIs/Data Structures
`struct fddi_statistics` embeds `struct net_device_stats gen` and adds SMT station identity/version fields, configuration and connection policy counters, station state, MAC neighbor addresses, frame/error counters, timing capabilities, path configuration, and two-port status arrays.

## Control Flow
There are no functions. Driver code fills the structure from hardware or firmware state, and users of the statistics read a stable layout through driver reporting paths.

## Dependencies
It includes `linux/netdevice.h` for generic statistics and `uapi/linux/if_fddi.h` for FDDI constants and address lengths.

## Integration Points
FDDI network drivers and legacy statistics/reporting paths use this structure to expose detailed interface diagnostics in addition to standard netdevice counters.

## Risks
The structure is large and layout-sensitive. Drivers must keep counter units and endian conversion consistent. Array dimensions assume the two-port FDDI model and UAPI address constants.

## Test/Build Signals
Compile coverage requires FDDI-capable driver builds. Runtime signals include successful stats retrieval, sane counter values after traffic/error injection, and absence of structure layout warnings.
