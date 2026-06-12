# Research: sources/linux/drivers/net/bonding/bond_3ad.c

## Purpose
Implements IEEE 802.3ad/LACP mode for the Linux bonding driver. It manages LACPDU and marker frames, port and aggregator state machines, aggregator selection policies, carrier decisions, link/speed changes, actor settings, and 802.3ad statistics export.

## Important APIs/data structures
Important public entry points include `bond_3ad_initialize()`, `bond_3ad_bind_slave()`, `bond_3ad_unbind_slave()`, `bond_3ad_state_machine_handler()`, `bond_3ad_lacpdu_recv()`, `bond_3ad_handle_link_change()`, `bond_3ad_adapter_speed_duplex_changed()`, `bond_3ad_set_carrier()`, `bond_3ad_get_active_agg_info()`, `bond_3ad_update_lacp_rate()`, `bond_3ad_update_lacp_active()`, `bond_3ad_stats_size()`, and `bond_3ad_stats_fill()`. Core state lives in `struct port`, `struct aggregator`, `struct bonding`, `struct slave`, LACPDU/marker structures, and `BOND_AD_INFO()` / `SLAVE_AD_INFO()` private areas.

## Control flow
Bond initialization sets actor system identity and arms aggregator selection. Binding a slave initializes its port, actor keys, LACP state, and one aggregator slot. The delayed work handler locks `mode_lock`, advances the aggregator-selection timer, selects the active aggregator when needed, then runs receive, periodic, selection, mux, transmit, and churn machines for each port before rearming work. LACPDU receive validates frame type and multicast destination, copies the header safely, and feeds `ad_rx_machine()` under the mode lock. Aggregator selection groups compatible ports by actor/partner keys and partner system, then chooses an active aggregator by policy: stable, bandwidth, count, or priority. Link and speed changes update actor keys, trigger reselection, and refresh the slave array.

## Dependencies
The file depends on bonding core helpers from `net/bonding.h`, LACP definitions from `net/bond_3ad.h`, netdevice/skbuff/etherdevice APIs, spinlocks, RCU, delayed work, ethtool speed/duplex values, and netlink attribute helpers for stats. It also uses bond slave state helpers to enable/disable collecting and distributing.

## Integration points
`bond_main` calls the public `bond_3ad_*` functions when the bond mode is 802.3ad. RX integration is through `bond_3ad_lacpdu_recv()` consuming LACPDU and marker frames. Carrier state integrates through `bond_3ad_set_carrier()` and minimum-link policy. Netlink/sysfs-facing code can request active aggregator info and stats through exported functions in this file. Slave-array update work and peer notification work are rearmed when state transitions affect active transmit/receive membership.

## Risks
The implementation is concurrency-sensitive: LACP receive, delayed state-machine work, slave unbind, and parameter updates coordinate through `mode_lock`, RCU, RTNL, atomics, and delayed work. Aggregator selection has many policy and compatibility conditions; errors can blackhole traffic or select unstable aggregators. State-machine timers are tick-based conversions from protocol times, so interval changes affect protocol compliance. Loopback LACPDU detection indicates cabling or switch configuration problems and must not be ignored.

## Test/build signals
Build inclusion comes from `bonding/Makefile` via `bond_3ad.o` in `bonding-objs` when bonding is built. Runtime signals include LACPDU/marker atomic stats, active aggregator info, carrier on/off decisions, link-change logs, and slave state notifications. There are no in-file tests; meaningful validation requires bonding mode 4 operation with LACP peers and netlink/stat inspection.
