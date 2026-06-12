# Research: sources/linux/net/dsa/port.h

## Purpose
This header declares the internal per-port operation surface for the DSA core.

## Important APIs and Data Structures
It declares functions for hardware timestamp capability, tag protocol assignment, port state, bridge/LAG membership, VLAN filtering, ageing, MST, MTU, FDB/MDB/VLAN operations, MRP, PHYLINK, shared-port OF link handling, HSR, tag_8021q VLANs, host flooding, and conduit changes.

## Control Flow
There is no executable control flow. The declarations define how `dsa.c`, `conduit.c`, `user.c`, and `switch.c` call into `port.c`.

## Dependencies
The header depends on `<net/dsa.h>`, Linux integer types, and forward declarations for netdevice, switchdev, PHY, and extack structures.

## Integration Points
`dsa.c` uses setup-related APIs, `conduit.c` uses LAG and hwtstamp validation, `user.c` uses bridge/LAG/VLAN/address APIs, and `switch.c` relies on shared state conventions established by these calls.

## Risks
This is a broad internal API; changes to signatures or semantics affect most DSA runtime behavior. Callers must respect context requirements from implementations, especially RTNL requirements for enable/disable, conduit changes, and PHYLINK operations.

## Test and Build Signals
Successful DSA core compilation checks prototype consistency. Runtime validation comes from port operations exercised through bridge, VLAN, LAG, and user netdev workflows.
