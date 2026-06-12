# Research: sources/linux/net/bridge/br_stp_timer.c

## Purpose

`br_stp_timer.c` owns bridge STP timer callbacks and timer initialization. It drives periodic config BPDU generation, message-age expiry, forward-delay state transitions, TCN retransmission, topology-change expiry, hold-timer delayed config transmission, and timer value reporting for userspace APIs.

## Important APIs/Data Structures

Exported functions are `br_stp_timer_init()`, `br_stp_port_timer_init()`, and `br_timer_value()`. Local callbacks are `br_hello_timer_expired()`, `br_message_age_timer_expired()`, `br_forward_delay_timer_expired()`, `br_tcn_timer_expired()`, `br_topology_change_timer_expired()`, and `br_hold_timer_expired()`.

The file manipulates `struct timer_list` fields in `struct net_bridge` and `struct net_bridge_port`: `hello_timer`, `tcn_timer`, `topology_change_timer`, `message_age_timer`, `forward_delay_timer`, and `hold_timer`.

## Control Flow

The hello timer locks the bridge, emits configuration BPDUs if the bridge device is up, and rearms itself while kernel STP is active. A message-age timeout means the neighbor's superior information expired; the port becomes designated, bridge configuration and port states are recomputed, and the bridge may become root. The forward-delay timer advances a port from listening to learning, then from learning to forwarding, triggering topology-change detection when appropriate and notifying netlink listeners.

The TCN timer retransmits topology-change notifications while the bridge is not root and the device is up. The topology-change timer clears `topology_change_detected` and calls `__br_set_topology_change(br, 0)`, which also restores ageing time. The hold timer sends a pending config BPDU once the rate-limit interval expires. `br_timer_value()` converts pending timer expiration deltas to USER_HZ clock ticks for sysfs and netlink.

## Dependencies

The file depends on kernel timers, jiffies/clock conversion, `br_private.h`, and `br_private_stp.h`. It calls STP core functions in `br_stp.c`, sends netlink notifications through `br_ifinfo_notify()`, and toggles carrier state through netdevice helpers. Timer callbacks take `br->lock` because they mutate STP state shared with BPDU receive and administrative operations.

## Integration Points

`br_stp_if.c` initializes and deletes these timers during bridge and port lifecycle changes. `br_stp.c` arms message-age, forward-delay, hello, TCN, topology-change, and hold timers as part of STP decisions. Netlink and sysfs expose timer values through `br_timer_value()`.

## Risks

Timer callbacks can race with port or bridge shutdown unless lifecycle code deletes timers in the right context. The forward-delay callback sends a netlink notification while holding the bridge lock, with an RCU read-side section around the notification call. Message-age expiry can cause root re-election and topology changes, so stale or incorrectly armed timers can destabilize the bridge. Timer value reporting returns zero for inactive timers, which userspace may interpret as no pending event.

## Test/Build Signals

Runtime tests should observe hello timer periodic BPDU generation, forward-delay transitions from blocking/listening/learning/forwarding, message-age expiry after superior BPDUs stop, repeated TCN transmission until acknowledgement, and topology-change timer ageing-time restoration. Sysfs and netlink timer attributes should show nonzero values while timers are pending and zero after deletion or expiry.

