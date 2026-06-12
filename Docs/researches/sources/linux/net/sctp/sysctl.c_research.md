# Research: sources/linux/net/sctp/sysctl.c

## Purpose
`sysctl.c` registers global and per-network-namespace SCTP sysctl controls under `net/sctp`. It exposes memory limits, retransmission timers, feature toggles, authentication, UDP encapsulation ports, PLPMTUD intervals, path-failure controls, and related validation logic.

## Important APIs/Data Structures
The global table `sctp_table` covers `sctp_mem`, `sctp_rmem`, and `sctp_wmem`. The per-net table `sctp_net_table` maps many fields in `struct netns_sctp`, including `rto_min`, `rto_max`, `pf_retrans`, `ps_retrans`, feature toggles, ports, scope policy, receive-window update shift, and autoclose limit. Public registration APIs are `sctp_sysctl_net_register`, `sctp_sysctl_net_unregister`, `sctp_sysctl_register`, and `sctp_sysctl_unregister`.

## Control Flow
At per-net registration, the static template table is duplicated and all `.data` pointers are relocated from `init_net.sctp` to the target net namespace. Cross-field min/max pointers for RTO and PF/PS retransmission are then repaired to point inside the same namespace. Custom handlers parse temporary values before committing them, so invalid writes do not partially update state. UDP port writes stop/restart the SCTP UDP socket under `sctp_sysctl_mutex` and update the control socket. Auth writes also update the endpoint on the control socket.

## Dependencies
The file depends on Linux sysctl APIs, SCTP namespace defaults, SCTP UDP encapsulation socket helpers, SCTP control sockets, and feature constants from SCTP headers.

## Integration Points
Network namespace setup/teardown calls the per-net register/unregister functions. SCTP module init/exit calls the global register/unregister functions. Transport and association code reads these namespace settings for timers, retransmission thresholds, feature negotiation defaults, and PLPMTUD behavior.

## Risks
Pointer relocation in copied sysctl tables is brittle when adding indexed entries; the index macros must stay aligned with table rows. UDP port changes can fail while restarting encapsulation and intentionally roll back to zero. Auth and port handlers lock sockets, so ordering with namespace teardown matters.

## Test/Build Signals
Build depends on `CONFIG_SYSCTL`. Tests should read/write each sysctl, validate min/max rejection, exercise per-net namespace isolation, change UDP encapsulation ports, and verify auth/control-socket state updates.
