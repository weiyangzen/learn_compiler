# Research: sources/linux/include/net/netns/can.h

## Purpose
Defines CAN protocol per-network-namespace state, including procfs entries, receive filter lists, statistics timer, and CAN gateway jobs.

## Important APIs/Data Structures
`struct netns_can` stores optional proc entries, the all-device receive list, receive-list lock, stats timer, package and receive-list stats pointers, and CAN gateway job hlist.

## Control Flow
Namespace initialization allocates receive lists/stats and proc entries. Receive paths consult filter lists under locking, the timer updates statistics, and gateway management adds/removes jobs from `cgw_list`.

## Dependencies
Depends on spinlocks, timers, procfs conditionals, CAN receive-list/stat structures, and hlist support.

## Integration Points
Embedded in `struct net` for CAN sockets, filters, proc reporting, and gateway infrastructure.

## Risks
Receive lists are shared by packet paths and control paths, so `rcvlists_lock` must protect mutations. Proc entries are conditional and must be created/removed with namespace lifetime.

## Test/Build Signals
Runtime signals include per-namespace CAN receive filtering, statistics updates, procfs files when enabled, and gateway job cleanup at namespace teardown.
