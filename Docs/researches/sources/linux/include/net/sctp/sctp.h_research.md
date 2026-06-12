# Research: sources/linux/include/net/sctp/sctp.h

## Purpose
This is the base internal SCTP header. It gathers subsystem prototypes, module globals, SNMP statistic helpers, sysctl/IPv6 configuration stubs, association lookup helpers, list/parameter walkers, and transport MTU/PLPMTUD inlines.

## Important APIs/data structures
- Protocol/socket/input/proc/offload/stream function declarations include connect, listen, receive, error handling, endpoint/transport hash management, primitive entry points, and stream reset/addition.
- `enum` SCTP MIB identifiers and `struct sctp_mib` define per-net SCTP counters.
- `SCTP_INC_STATS`, `__SCTP_INC_STATS`, and `SCTP_DEC_STATS` wrap generic SNMP counter macros.
- Inlines include `sctp_assoc2id()`, `sctp_assoc_to_state()`, `sctp_list_dequeue()`, `sctp_skb_set_owner_r()`, parameter/error/FWDTSN walkers, address-family mapping, hash functions, state/style predicates, v4/v6 mapping, MTU payload calculation, PMTU checks, PLPMTUD reset/update, and `sctp_sock_set_nodelay()`.

## Control flow
High-level SCTP operations enter through socket, primitive, and input prototypes declared here. Inline helpers support common flow: translate ids and states, walk chunk parameters with bounds checks, assign skb receive ownership, compute route/transport MTU payload, update PMTU state, and enable/disable PLPMTUD timers based on transport flags.

## Dependencies
It includes core Linux networking/socket headers, optional IPv6 route headers, SCTP `structs.h` and `constants.h`, uaccess, slab, proc, spinlock, idr, and SNMP support.

## Integration points
This header ties SCTP to inet protocol registration, net namespace stats, socket callbacks, route lookup, transport hashtables, sysctls, IPv6 optional support, stream schedulers, and user-visible SCTP info queries.

## Risks
Parameter-walking macros rely on careful pointer and length checks; misuse can overrun malformed chunks. MTU helpers assume valid transport/socket address-family metadata. PLPMTUD timer reference handling must match transport refcounts. State conversion intentionally offsets kernel states for UAPI compatibility.

## Test/build signals
Build variants include IPv6 enabled/disabled, sysctl enabled/disabled, SCTP module/static builds, and debug object counting. Runtime signals include SCTP connect/listen/send/receive, parameter parsing of malformed chunks, PMTU changes, UDP encapsulation, PLPMTUD timers, and `/proc`/SNMP counter updates.
