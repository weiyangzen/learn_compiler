# Research: sources/linux/drivers/net/dsa/mv88e6xxx/hwtstamp.c

## Purpose
`hwtstamp.c` provides hardware timestamping support for mv88e6xxx PTP-capable switches. It exposes ethtool timestamp capabilities, applies per-port hwtstamp configuration, classifies TX/RX PTP packets, reads hardware timestamp FIFOs/registers, and initializes global/per-port PTP timestamping registers.

## Important APIs/data structures
Public functions include `mv88e6xxx_get_ts_info()`, `mv88e6xxx_port_hwtstamp_set()`, `mv88e6xxx_port_hwtstamp_get()`, `mv88e6xxx_port_rxtstamp()`, `mv88e6xxx_port_txtstamp()`, `mv88e6xxx_hwtstamp_work()`, `mv88e6xxx_hwtstamp_setup()`, `mv88e6352_hwtstamp_port_enable()`, `mv88e6352_hwtstamp_port_disable()`, `mv88e6165_global_enable()`, and `mv88e6165_global_disable()`. It uses `struct mv88e6xxx_port_hwtstamp`, per-port RX queues, `tx_skb`, state bits, and `chip->tstamp_tc`.

## Control flow
Configuration clears the per-port enabled bit, validates TX type and RX filter against PTP ops, increments or decrements `chip->enable_count`, and calls global/port enable or disable callbacks under the register lock. RX path accepts only configured PTP v2 event packets, queues peer-delay responses separately, stores the PTP packet type in `skb->cb`, and schedules PTP worker processing. The worker drains queued RX packets, reads arrival timestamp blocks, matches sequence IDs, converts raw cycles to timecounter nanoseconds, attaches skb timestamps, and forwards packets. TX path clones eligible packets, enforces one outstanding timestamp per port, records sequence ID and start time, and worker polling reads departure status until valid or timeout.

## Dependencies
This file depends on `chip.h`, `global2.h`, `hwtstamp.h`, `ptp.h`, Linux PTP classification, SKB timestamp APIs, phc/timecounter state, and AVB/PTP ops reachable from `chip->info->ops`.

## Integration points
DSA port timestamp callbacks call the get/set/RX/TX functions. PTP clock worker calls `mv88e6xxx_hwtstamp_work()`. Global2 AVB ops provide register access. The PTP setup path initializes ethertype, event message mask, arrival pointer, and 6341 MAC timestamp mode.

## Risks
`chip->enable_count` is incremented/decremented without checking the previous per-port enabled state, so repeated equivalent config calls can unbalance global enablement if higher layers call them unexpectedly. TX timestamping allows only one outstanding skb per port and drops clones on contention or timeout. RX hardware holds limited timestamp state, so queued frames can miss timestamps if overwritten or if sequence matching fails. `skb->cb` storage must not conflict with other users in this path.

## Test/build signals
Build signals require `CONFIG_NET_DSA_MV88E6XXX_PTP` and PTP classifying APIs. Runtime signals include `ethtool -T` reporting hardware timestamp support, `SIOCSHWTSTAMP` accepting PTP v2 event filters, PTP packets receiving RX/TX hardware timestamps, timeout warnings not appearing under normal traffic, and 6341 devices timestamping at the MAC.
