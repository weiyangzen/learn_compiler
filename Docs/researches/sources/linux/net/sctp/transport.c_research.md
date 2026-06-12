# Research: sources/linux/net/sctp/transport.c

## Purpose
`transport.c` implements the SCTP remote transport-address abstraction. It owns transport allocation, reference/timer lifetime, route and PMTU handling, PLPMTUD state transitions, RTO calculation, congestion-window adjustment, burst limiting, reset, and retransmission scheduling.

## Important APIs/Data Structures
Public APIs include `sctp_transport_new`, `sctp_transport_free`, timer reset helpers, `sctp_transport_set_owner`, `sctp_transport_pmtu`, `sctp_transport_pl_send`, `sctp_transport_pl_recv`, `sctp_transport_update_pmtu`, `sctp_transport_route`, `sctp_transport_hold`, `sctp_transport_put`, `sctp_transport_update_rto`, `sctp_transport_raise_cwnd`, `sctp_transport_lower_cwnd`, burst limit/reset helpers, `sctp_transport_timeout`, `sctp_transport_reset`, `sctp_transport_immediate_rtx`, and dst release/confirm helpers. Core state is `struct sctp_transport`, including timers, destination cache, PMTU/PLPMTUD fields, RTO/SRTT/RTTVAR, cwnd/ssthresh, flight size, error counters, and association owner.

## Control Flow
Initialization copies the peer address, selects address-family operations, sets default RTO and path thresholds, initializes lists/timers, and seeds heartbeat nonce. Free marks the transport dead, deletes active timers while dropping timer-held references, and releases the final reference. Routing refreshes dst/source address and derives PMTU. PLPMTUD send/receive/toobig handlers transition among BASE, ERROR, SEARCH, and COMPLETE states. RTO updates implement RFC formulas with namespace-configured alpha/beta. Cwnd raising handles slow start and congestion avoidance; lowering handles timeout, fast retransmit, ECNE, and inactive-path cases.

## Dependencies
The file depends on SCTP association/outqueue code, timer callbacks, address-family/path-family ops, dst APIs, random bytes, net namespace SCTP sysctls, and retransmit routines.

## Integration Points
Associations own transports and select active paths. Packet output resets T3 and heartbeat timers. SACK processing updates RTO and cwnd. ICMP/PTB and PLPMTUD probe events update PMTU. Teardown uses RCU for final memory release.

## Risks
Timer reference accounting is subtle: every successful `mod_timer` from inactive state takes a transport reference that must be released when deleted or fired. PMTU updates interact with route cache lifetime and PLPMTUD state. Congestion logic must preserve RFC errata behavior and avoid increasing cwnd when fast recovery or underutilization forbids it.

## Test/Build Signals
Tests should cover transport create/free under active timers, route refresh, PMTU-too-low handling, PLPMTUD state transitions, RTO alpha/beta sysctl changes, cwnd raise/lower paths, burst limiting, and immediate retransmission.
