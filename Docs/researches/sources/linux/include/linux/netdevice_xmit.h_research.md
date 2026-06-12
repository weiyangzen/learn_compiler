# Research: sources/linux/include/linux/netdevice_xmit.h

## Purpose
`netdevice_xmit.h` defines the compact per-context transmit bookkeeping used by the networking stack. It is separated from `netdevice.h` so transmit recursion, batching, and optional redirect/duplication state can be embedded where needed without pulling in the full network-device interface.

## Important APIs/Data Structures
- `struct netdev_xmit` stores transmit recursion depth in `recursion` and batching intent in `more`.
- Under `CONFIG_NET_EGRESS`, `skip_txqueue` records whether egress handling should bypass TX queue selection.
- Under `CONFIG_NET_ACT_MIRRED`, `MIRRED_NEST_LIMIT` is set to 4 and the structure carries `sched_mirred_nest` plus a stack of mirrored devices to limit nested mirred action recursion.
- Under `CONFIG_NF_DUP_NETDEV`, `nf_dup_skb_recursion` tracks recursion caused by netfilter packet duplication at netdev level.

## Control Flow
The file has no executable functions. Its state is read and mutated by transmit-path code, usually through helpers declared in `netdevice.h`. A transmit attempt increments recursion state before re-entering device transmit logic and decrements it after completion; batching users set `more` to delay expensive hardware doorbells; optional mirred and netfilter duplication paths use their counters to avoid unbounded recursive forwarding.

## Dependencies
The only source-level dependency is a forward declaration of `struct net_device`; the optional fields depend on kernel configuration symbols. The header is included by `netdevice.h`, and the resulting structure is used from per-CPU `softnet_data` or task state depending on the preemption model.

## Integration Points
The structure integrates with qdisc transmit, driver `ndo_start_xmit` calls, traffic-control mirred actions, netfilter netdev duplication, and `xmit_more` batching helpers. It is also part of the recursion checks exposed by `dev_recursion_level()`, `dev_xmit_recursion()`, `dev_xmit_recursion_inc()`, and `dev_xmit_recursion_dec()` in `netdevice.h`.

## Risks
The main risks are silent layout changes under different configs and missed recursion accounting in reentrant transmit paths. Incorrect `more` state can either hurt batching performance or delay packets. Mirred and duplication counters are protection mechanisms; bypassing them can produce packet loops or stack exhaustion.

## Test/Build Signals
Builds should cover configurations with and without `CONFIG_NET_EGRESS`, `CONFIG_NET_ACT_MIRRED`, and `CONFIG_NF_DUP_NETDEV`. Runtime signals include successful traffic-control mirred nesting tests, netfilter duplication tests, and transmit recursion limit tests without warnings or packet leaks.
