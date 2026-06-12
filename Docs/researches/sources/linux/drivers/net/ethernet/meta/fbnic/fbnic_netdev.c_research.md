# Research: sources/linux/drivers/net/ethernet/meta/fbnic/fbnic_netdev.c

## Purpose

This file implements the Linux `net_device` layer for FBNIC. It handles open/stop, queue setup, address filtering, MTU changes, hardware timestamp configuration, XDP program attachment, statistics, feature advertisement, netdev allocation, and registration.

## Important APIs/Data Structures

- `__fbnic_open()`, `fbnic_open()`, and `fbnic_stop()` own the interface lifecycle around NAPI vectors, queue resources, firmware ownership, PTP time, interrupts, RSS, and phylink.
- `__fbnic_set_rx_mode()` synchronizes netdev unicast, multicast, broadcast, promiscuous, all-multicast, BMC, RSS, RPC, MACDA, and TCE TCAM state.
- `fbnic_hwtstamp_get()` and `fbnic_hwtstamp_set()` maintain `fbn->hwtstamp_config` and trigger RSS/rule updates when timestamp filters change.
- `fbnic_get_stats64()` and `fbnic_stat_ops` aggregate software queue stats with hardware stats.
- `fbnic_netdev_alloc()`, `fbnic_netdev_register()`, and `fbnic_netdev_free()` bind `struct fbnic_net`, `struct net_device`, phylink, RSS defaults, features, queue operations, and the DSN-derived MAC address.

## Control Flow

Opening the device allocates NAPI vectors, allocates DMA/page-pool resources, sets real queue counts, requests host firmware ownership, starts PTP time refresh, initializes firmware heartbeat, requests MAC IRQs, initializes BMC/RSS rules, and resumes phylink. On success, `fbnic_up()` enables queues and traffic. Stop reverses the path: frees IRQs, suspends phylink, brings queues down, stops time, releases firmware ownership, resets netdev queues, and frees resources.

Receive-mode updates first ensure the primary host MAC and broadcast filter exist, then synchronize kernel address lists into the RPC MACDA table. If TCAM space runs out, the path falls back to unicast or multicast promiscuous rules, updates BMC all-multicast state, sifts BMC-only MACDA entries, and writes action/MAC/TCE tables.

## Dependencies

The file depends on Linux netdev, etherdevice, IPv6, XDP/BPF, queue stats, and hardware timestamping APIs. Driver-local dependencies include `fbnic.h`, `fbnic_netdev.h`, `fbnic_txrx.h`, `fbnic_rpc.h`, phylink declarations, PTP helpers, firmware mailbox helpers, debug hooks, and hardware statistics functions.

## Integration Points

- PCI probe allocates and registers the netdev after MAC, firmware, MDIO, and devlink setup.
- `fbnic_pci.c` calls `fbnic_up()`, `fbnic_down()`, and `fbnic_down_noidle()` for normal service, PM, and error recovery.
- `fbnic_txrx.c` supplies xmit, queue management, resource, and NAPI operations installed here.
- `fbnic_rpc.c` supplies RSS and TCAM programming called during receive-mode changes and timestamp filter changes.
- `fbnic_phylink.c` supplies pause, ksettings, FEC, and phylink lifecycle helpers used by ethtool-facing code.

## Risks

- Open error unwinding has many external resources. Ordering mistakes can leak NAPI vectors, DMA resources, PTP workers, firmware ownership, or IRQs.
- `__fbnic_set_rx_mode()` coordinates host and BMC TCAM ownership; regressions can blackhole host traffic or steal BMC traffic.
- Hardware timestamp filter widening reports `HWTSTAMP_FILTER_SOME`, so consumers must tolerate imprecise filtering.
- XDP single-buffer enforcement depends on MTU and HDS threshold; incorrect checks can pass fragmented frames to XDP programs that do not support frags.

## Test/Build Signals

- Build should catch drift in netdev ops, stat ops, timestamp APIs, and queue management APIs.
- Runtime tests should cover `ip link set up/down`, MAC address changes, MTU changes with and without XDP, multicast overflow fallback, promiscuous/allmulti, timestamp filter changes, and stats queries.
- Probe should fail netdev registration if DSN-derived MAC is invalid, while still allowing PCI init-failure mode elsewhere in the driver.
