# Research: sources/linux/include/linux/if_team.h

## Purpose
This header defines the kernel interface for team network devices: port state, mode operations, option registration, statistics, transmit selection helpers, and module aliases.

## Important APIs/Data Structures
`team_pcpu_stats` stores synchronized per-CPU RX/TX counters and drops. `team_port` tracks a slave device, TX hash/list nodes, team pointer, TX index, RX/TX enablement, link state, user overrides, change/removal flags, original device identity, priority, queue ID, and private mode storage. `team_mode_ops`, `team_option`, `team_gsetter_ctx`, `team_mode`, and `team` describe mode callbacks, option plumbing, mode metadata, and the master device state.

## Control Flow
Mode modules register `team_mode` objects. Team core invokes mode callbacks on init/exit, receive/transmit, port enter/leave, address changes, and TX-disable events. Inline helpers check port state under RCU, map numeric hashes to TX port indexes, find TX-capable ports, and send SKBs through the selected port or netpoll.

## Dependencies
It depends on netpoll, qdisc skb control blocks, Linux types, and team UAPI definitions.

## Integration Points
Team core, load-balance/failover mode modules, netlink option handling, queue override mapping, and netpoll use this header.

## Risks
RCU and READ_ONCE usage are central to safe port state reads. Queue mapping is copied from qdisc control data and must match field size. Mode private data sizing must align with allocated storage.

## Test/Build Signals
Signals include team mode module builds, port add/remove tests, failover/link-change behavior, netpoll transmit, option netlink tests, and lockdep/RCU diagnostics.
