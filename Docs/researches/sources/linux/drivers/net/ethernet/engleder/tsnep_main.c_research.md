# Research: sources/linux/drivers/net/ethernet/engleder/tsnep_main.c

## Purpose
`tsnep_main.c` is the core platform driver for the Engleder TSN endpoint Ethernet MAC. It owns device probing/removal, netdev operations, PHY/MDIO setup, IRQ/NAPI plumbing, TX/RX DMA rings, XDP and AF_XDP data paths, MAC address/filter programming, statistics, and feature wiring to the TSNEP PTP, taprio, RX flow classification, and ethtool support files.

## Important APIs/Data Structures
- `tsnep_probe()` and `tsnep_remove()` register the `platform_driver` for `engleder,tsnep`.
- `tsnep_netdev_ops` exposes open/close, transmit, ioctl, multicast filtering, stats, MAC address, loopback feature handling, timestamp extraction, TC setup, BPF/XDP setup, XDP xmit, AF_XDP wakeup, and hwtstamp operations.
- `struct tsnep_adapter`, `struct tsnep_queue`, `struct tsnep_tx`, and `struct tsnep_rx` are the central private objects manipulated here.
- TX entries carry mapped skb fragments, inline data, XDP frames, XSK descriptors, timestamp state, owner counters, and user flags.
- RX entries carry page-pool pages or XSK buffers plus descriptor/writeback state.
- `tsnep_enable_xsk()` and `tsnep_disable_xsk()` are exported to `tsnep_xdp.c` for AF_XDP pool switching.

## Control Flow
Probe allocates a multiqueue netdev, maps registers, reads hardware type/version/queue count, initializes queues, DMA mask, MAC address, MDIO/PHY, PTP, TC, RXNFC, netdev ops, ethtool ops, and XDP feature flags, then registers the netdev. Opening the device creates TX/RX rings for each queue, registers NAPI and IRQs, sets real queue counts, enables link interrupts, connects the PHY, and enables queues. Interrupts acknowledge hardware status, mask queue interrupts, and schedule NAPI. NAPI drains TX completions, receives page-pool or zero-copy packets, runs XDP actions, refills RX descriptors, re-enables IRQs, and reschedules if work raced with interrupt enabling. Closing reverses PHY, queue, IRQ, NAPI, and ring state.

## Dependencies
- Kernel networking core: `net_device`, NAPI, skb, netdev queues, ethtool, TC, PHYLIB, MDIO, platform devices, DMA APIs.
- XDP stack: `bpf_prog_run_xdp()`, `xdp_do_redirect()`, `xdp_return_frame_rx_napi()`, page-pool helpers, AF_XDP socket driver helpers.
- TSNEP local modules referenced through `tsnep.h`: PTP, TC, RXNFC, ethtool/selftests, and XDP setup helpers.
- Hardware register definitions come from `tsnep_hw.h`.

## Integration Points
- `ndo_setup_tc` forwards to `tsnep_tc_setup()`.
- `ndo_hwtstamp_get/set` forwards to `tsnep_ptp_hwtstamp_get()` and `tsnep_ptp_hwtstamp_set()`.
- `ndo_bpf` forwards program and XSK pool setup to `tsnep_xdp_setup_prog()` and `tsnep_xdp_setup_pool()`.
- RX timestamp metadata is exposed through `ndo_get_tstamp`, while TX timestamps are returned from descriptor writeback.
- Device tree supplies compatible string, MAC address, PHY mode, PHY handle, MDIO child node, suppress-preamble, memory resource, and IRQ names.

## Risks
- TX/RX descriptor ownership uses counters, memory barriers, and a TX owner user flag; ordering mistakes can produce false completions or stale DMA data.
- AF_XDP runtime switching disables queues and repopulates rings; failures in page preservation or XSK buffer setup can leave RX empty or leak buffers.
- Queue interrupt masking and NAPI completion explicitly handle races; regressions can cause missed packets or interrupt storms.
- The driver assumes queue 0 exists and additional queues require dedicated IRQ names.
- Hardware timestamping depends on inline RX metadata layout and TX extended writeback flags.

## Test/Build Signals
- Build coverage requires the TSNEP driver and its companion objects selected in the Engleder Ethernet driver build.
- Runtime signals include successful `register_netdev()`, version and gate-control probe messages, PHY link prints, PHC registration messages, and functional `ip link set up/down`.
- Exercise TX/RX with fragmented skb traffic, multicast/promiscuous mode changes, `ethtool -S`, hardware timestamp configuration, XDP pass/drop/tx/redirect, AF_XDP zero-copy, multiqueue IRQ paths, and taprio offload.
