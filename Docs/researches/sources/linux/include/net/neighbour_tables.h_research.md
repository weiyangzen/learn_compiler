# Research: sources/linux/include/net/neighbour_tables.h

## Purpose
This header provides numeric indexes for built-in neighbour tables.

## Important APIs and Data Structures
The enum defines `NEIGH_ARP_TABLE`, `NEIGH_ND_TABLE`, and `NEIGH_NR_TABLES`.

## Control Flow
Neighbour table registration code can use these indexes to place ARP and IPv6 ND tables in fixed slots and size arrays by `NEIGH_NR_TABLES`.

## Dependencies
It has no external dependencies beyond inclusion by neighbour-cache code.

## Integration Points
It is included by `neighbour.h` and any code that needs stable neighbour table IDs.

## Risks
The risk is low, but changing enum order would break array indexing assumptions in neighbour table initialization.

## Test and Build Signals
Build signals are neighbour subsystem compilation. Runtime signal is correct ARP and ND table selection by index.
