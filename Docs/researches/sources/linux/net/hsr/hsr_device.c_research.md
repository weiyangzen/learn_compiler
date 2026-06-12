# Research: sources/linux/net/hsr/hsr_device.c

## Purpose
Implements virtual HSR/PRP net_device operations, supervision frame generation, timers, port teardown, VLAN propagation, feature handling, exported port queries, and device finalization.

## Important APIs/Data Structures
- `hsr_device_ops` supplies netdev operations: MTU change, open/stop, xmit, RX flag changes, feature fixup, multicast/unicast sync, and VLAN add/kill.
- `hsr_ops` and `prp_ops` provide protocol-specific callbacks for supervision, tagging, duplicate/drop behavior, frame parsing, and SAN handling.
- Timers: `announce_timer`, `announce_proxy_timer`, `prune_timer`, and `prune_proxy_timer`.
- Exported helpers include `is_hsr_master()`, `hsr_get_port_ndev()`, and `hsr_get_port_type()`.

## Control Flow
Carrier and operstate are derived from slave administrative/carrier state; announce timers start only when the master is running and operational. Transmit from the master resets skb headers, locks `seqnr_lock`, and delegates to `hsr_forward_skb()`.

Supervision frame helpers allocate control skbs, build HSR or PRP supervision tags/payloads, manage sequence numbers, optionally add RedBox TLVs, pad to Ethernet minimum size, and forward through the HSR forwarding path. Timer callbacks send supervision frames and rearm based on protocol intervals.

`hsr_dev_finalize()` initializes private lists/locks, sets the master MAC from slave A, selects HSR or PRP ops, creates the self node, initializes sequence numbers/timers/multicast address, adds the master port, detects offload/VLAN capabilities, registers the netdev, adds slave ports, optionally adds interlink/RedBox state, initializes debugfs, and starts pruning. Error paths remove ports, self node, and possibly unregister the netdev.

## Dependencies
- Slave management via `hsr_add_port()`/`hsr_del_port()`.
- Frame registry and forwarding helpers from `hsr_framereg.c` and `hsr_forward.c`.
- Netdevice, VLAN, timer, RTNL, and Ethernet helpers.
- Protocol constants and private structures from `hsr_main.h`.

## Integration Points
- Called by HSR netlink creation code through `hsr_dev_setup()` and `hsr_dev_finalize()`.
- `hsr_main.c` notifier invokes carrier/operstate updates and port deletion.
- Forwarding path calls protocol ops declared here through `hsr->proto_ops`.

## Risks
- Finalization interleaves netdev registration and port attachment; error unwinding must remove partially added ports and self node correctly.
- Supervision frame generation holds `seqnr_lock` while padding and forwarding; changes must avoid long or sleeping operations under spinlock.
- PRP modifies slave B MAC to match slave A, which can surprise lower-layer assumptions.
- VLAN add unwinding must remain symmetric for slave A/B failures.

## Test/Build Signals
- Built under `CONFIG_HSR`.
- No direct tests in this file, but PRP duplicate-discard tests exercise callbacks from `prp_ops` through frame registry helpers.
- Runtime signals include netdev warnings for down slaves, MTU errors, and supervision allocation failure.
