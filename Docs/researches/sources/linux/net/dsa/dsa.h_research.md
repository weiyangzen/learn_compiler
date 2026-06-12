# Research: sources/linux/net/dsa/dsa.h

## Purpose
This internal header declares shared DSA core helpers used across lifecycle, port, switch, conduit, and user-facing code.

## Important APIs and Data Structures
It declares `dsa_tree_list` and helper APIs for work scheduling, LAG mapping, bridge lookup/numbering, database comparison, conduit lookup/state notifications, and tag protocol changes.

## Control Flow
The header contains no executable code. It defines the common call surface that lets files such as `dsa.c`, `port.c`, `switch.c`, and `conduit.c` coordinate tree-level state.

## Dependencies
The header depends on Linux list/types headers and forward-declared DSA/netdevice/workqueue structures.

## Integration Points
`port.c` uses bridge, LAG, DB, and tag-change helpers. `switch.c` uses `dsa_tree_list` for broadcasts and `dsa_db_equal()` for refcounted address entries. `conduit.c` invokes tag protocol changes and conduit state notifications.

## Risks
This header exposes global DSA tree state internally. Callers must respect locking documented in implementations, especially `dsa2_mutex` for tree changes and RTNL for tag/conduit-related netdevice operations.

## Test and Build Signals
Successful DSA core compilation validates the prototypes. Runtime behavior is covered by the implementation files that use these declarations.
