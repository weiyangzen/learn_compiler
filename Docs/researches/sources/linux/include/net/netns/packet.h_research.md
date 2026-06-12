# Research: sources/linux/include/net/netns/packet.h

## Purpose
Defines packet-socket per-network-namespace socket list state.

## Important APIs/Data Structures
`struct netns_packet` stores `sklist_lock` and the packet socket hlist.

## Control Flow
Packet socket creation/removal updates the hlist under the mutex; receive or management paths iterate it according to packet socket locking rules.

## Dependencies
Depends on hlist/RCU list support and mutexes.

## Integration Points
Embedded in `struct net` for AF_PACKET socket bookkeeping.

## Risks
Socket list mutation must hold `sklist_lock`; readers must follow the established locking/RCU pattern from packet socket code.

## Test/Build Signals
Runtime signals include packet socket list updates across namespace lifecycle and safe cleanup on socket close or namespace teardown.
