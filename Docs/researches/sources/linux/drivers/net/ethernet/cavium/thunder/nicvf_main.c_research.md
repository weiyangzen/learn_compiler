# Research: sources/linux/drivers/net/ethernet/cavium/thunder/nicvf_main.c

## Purpose
This file is the PCI and netdevice-facing implementation of the Cavium Thunder NIC Virtual Function driver. It probes NIC VF PCI functions, negotiates configuration with the PF through mailbox messages, registers the Linux network device, opens and stops queue resources, handles interrupts and NAPI polling, and exposes runtime features such as RSS, VLAN stripping, loopback, XDP, multicast filtering, MTU changes, hardware timestamping, statistics, reset recovery, and transmit.

## Important APIs/Data Structures
- `nicvf_driver` binds the supported Thunder NIC VF PCI device IDs and supplies `nicvf_probe`, `nicvf_remove`, and `nicvf_shutdown`.
- `nicvf_netdev_ops` wires the netdevice entry points: open/stop, start_xmit, change_mtu, set_mac_address, stats64, tx_timeout, feature changes, XDP setup, rx mode, and hwtstamp get/set.
- `struct nicvf` is the main private state, populated here with PCI device, register base, queue counts, mailbox flags, primary/secondary queue-set pointers, PTP state, work items, and per-CPU driver stats.
- `union nic_mbx` messages are used for VF-to-PF operations including READY, CFG_DONE, RSS, CPI, secondary queue-set allocation, MAC address changes, link state, BGX stats, multicast mode, loopback, PTP configuration, shutdown, and max-frame-size updates.
- Register helpers `nicvf_reg_write`, `nicvf_reg_read`, `nicvf_queue_reg_write`, and `nicvf_queue_reg_read` are exported to queue code and assume ThunderX register ordering.
- NAPI state is tracked with per-CQ `struct nicvf_cq_poll`, and completion entries are decoded through `struct cqe_rx_t` and `struct cqe_send_t`.

## Control Flow
Probe enables PCI, requests regions, configures a 48-bit DMA mask, allocates a multi-queue Ethernet netdevice, maps the VF register BAR, allocates per-CPU stats, initializes a queue set, registers the mailbox interrupt, sends READY and VF pointer mailbox messages, discovers pass1/T88 behavior, sets queue counts and features, creates the RX-mode workqueue, registers the netdevice, and attaches ethtool operations. Secondary queue-set-only VFs return after mailbox setup because the primary VF owns the visible netdevice.

Open registers the mailbox interrupt if needed, allocates one NAPI object per completion queue, resolves a generated or pending MAC address, initializes queue-error and RBDR refill tasklets, configures CPI, requests secondary queue sets for high queue counts, links secondary VFs back to the primary VF, configures PTP and RSS/max frame size on primary VFs, registers queue interrupts, enables the hardware queue set and data transfer resources, enables CQ/RBDR/QS error interrupts, sends CFG_DONE to the PF, and starts periodic link-status checks. Stop sends SHUTDOWN, stops carrier and TX queues, recursively stops secondary queue sets, disables interrupts, synchronizes IRQs and NAPI, kills tasklets/work, tears down queue resources, disables the queue set and mailbox interrupt, unregisters interrupts, frees NAPI state, clears pending PTP SKBs, and restores primary-VF pointers.

Transmit begins in `nicvf_xmit`, drops too-short packets, adjusts queue IDs when XDP TX queues are reserved, chooses a secondary queue set if the queue index exceeds the primary queue-set capacity, appends the skb through `nicvf_sq_append_skb`, and stops/wakes the Linux TX queue based on descriptor availability. Completion processing begins in the CQ interrupt handler, disables the CQ interrupt, schedules NAPI, and `nicvf_poll` delegates to `nicvf_cq_intr_handler`, which drains CQEs, dispatches RX, TX, and PTP timestamp completions, rings the CQ doorbell, returns SQ descriptors, completes TX accounting, handles XDP TX doorbells, and wakes stopped TX queues.

RX processing checks CQE errors, redirects secondary queue-set packets to the primary netdevice, optionally runs an XDP program for single-buffer packets, builds an SKB from receive buffers otherwise, applies timestamp and RSS hash metadata, handles checksum/VLAN metadata, records the RX queue, and submits to GRO or the stack. XDP setup stops a running device, swaps the BPF program, recomputes XDP TX queue reservations and secondary queue-set needs, and reopens the interface.

## Dependencies
- Internal Cavium headers `nic_reg.h`, `nic.h`, `nicvf_queues.h`, `thunder_bgx.h`, and `../common/cavium_ptp.h`.
- Linux PCI, MSI-X, netdevice, NAPI, SKB, VLAN, XDP/BPF, IOMMU, ethtool, PTP timestamping, workqueue, tasklet, and IRQ affinity APIs.
- Queue lifecycle and descriptor operations from `nicvf_queues.c`.
- PF firmware/driver behavior via mailbox ACK/NACK and configuration messages.
- BGX exported behavior indirectly through mailbox messages and BGX stats/link structures.

## Integration Points
- `nicvf_queues.c` supplies queue resource allocation, data-transfer configuration, TX descriptor construction, RX buffer conversion, interrupt mask helpers, and CQE error accounting used by this file.
- `thunder_bgx.h` provides BGX constants, link status, stats counts, multicast mode bits, and PFC structures carried through mailbox exchanges.
- The PF side is expected to assign VF IDs, MAC address, node, TNS mode, secondary queue sets, loopback support, RSS size, BGX link changes, PFC state, and BGX stats.
- The Linux network stack enters through `nicvf_netdev_ops`, while ethtool support is attached through `nicvf_set_ethtool_ops`.
- XDP hooks integrate with `ndo_bpf`, `bpf_prog_run_xdp`, XDP TX queues, and per-RQ `xdp_rxq_info` from queue setup.
- PTP uses `cavium_ptp_get`, `cavium_ptp_tstamp2time`, `skb_tstamp_tx`, and the hwtstamp netdevice callbacks.

## Risks
- Mailbox operations are synchronous with a timeout and serialized by `rx_mode_mtx`; PF stalls or missing ACKs can block feature setup and open paths.
- Secondary queue-set pointers are exchanged through mailbox messages as raw pointer values, so PF/VF coordination and lifetime ordering are critical.
- XDP is limited to non-pass1 silicon and MTUs at or below `MAX_XDP_MTU`; larger frames or multi-buffer packets bypass XDP handling.
- Queue stop/wake uses descriptor counters, carrier state, and memory barriers; mistakes can leave TX queues wedged or overrun SQ descriptors.
- PTP TX timestamping supports only one outstanding timestamped SKB and ignores timestamp requests on TSO packets.
- Reset recovery calls stop/open from workqueue context; cleanup ordering must stay compatible with pending IRQ, tasklet, delayed work, NAPI, and secondary queue-set activity.

## Test/Build Signals
- Build coverage requires `nicvf_main.c` to compile with the Cavium Thunder NIC VF configuration and the queue, NIC register, BGX, and PTP headers available.
- Runtime signals include successful PCI probe, mailbox READY/CFG_DONE ACKs, netdevice registration, MSI-X allocation, queue interrupt registration, carrier changes from BGX link messages, and clean open/stop cycles.
- Feature validation should cover primary and secondary queue-set operation, RSS and CPI modes, TX/RX traffic, VLAN stripping toggles, MTU changes, XDP attach/detach and XDP_TX, hwtstamp get/set, multicast/promiscuous mode workqueue updates, loopback feature handling, stats reads, and tx-timeout reset.
