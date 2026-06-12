# Research: sources/linux/drivers/net/can/xilinx_can.c

## Purpose
This file implements the SocketCAN network driver for Xilinx CAN, Zynq CANPS, AXI CAN FD 1.0, and AXI CAN FD 2.0 controllers. It maps the controller register set, registers a `net_device`/CAN device, handles transmit and receive paths, reports CAN error states, exposes optional ECC counters through ethtool stats, and manages runtime/system power for clocks, reset, and an optional transceiver PHY.

## Important APIs/data structures
The central state is `struct xcan_priv`, which embeds `struct can_priv`, TX FIFO/mailbox counters, a NAPI instance, endian-specific register accessors, clocks, reset control, transceiver, device type flags, and u64 ECC counters protected by `u64_stats_sync`. `struct xcan_devtype_data` selects controller type, hardware feature flags, clock name, bit timing constants, and bit-field shifts. The driver provides `net_device_ops` (`xcan_open`, `xcan_close`, `xcan_start_xmit`) and `ethtool_ops` for timestamp info and ECC stat strings/values. Device-tree match data chooses between `xcan_zynq_data`, `xcan_axi_data`, `xcan_canfd_data`, and `xcan_canfd2_data`.

## Control flow
Probe maps registers, reads FIFO/mailbox depth properties, allocates a CAN device with echo slots, resets the controller, configures CAN/CAN FD capabilities, gets IRQ/clocks/transceiver, detects register endianness, adds NAPI, registers the CAN device, and initializes optional CAN FD 2 acceptance filter and ECC counters. Opening powers the transceiver, resumes runtime PM, requests the IRQ, resets to configuration mode, opens the CAN core, starts the chip, enables NAPI, and starts the queue. TX converts SocketCAN frame IDs/DLC/data into Xilinx frame registers, then either writes the classic TX FIFO or a single CAN FD mailbox. RX is NAPI-driven: the IRQ masks RX interrupts and schedules `xcan_rx_poll`, which drains either static RX FIFO registers or CAN FD message RAM slots and re-enables interrupts. `xcan_interrupt` dispatches sleep/wakeup, TX completion, error/ECC processing, and RX scheduling.

## Dependencies
The file depends on Linux CAN core helpers (`alloc_candev`, `open_candev`, `register_candev`, CAN FD/TDC helpers, error skb helpers), netdev/NAPI, platform device resources, device tree properties, clocks, reset controller, runtime PM, optional PHY transceiver support, endian I/O helpers, spinlocks, and u64 stat synchronization.

## Integration points
It integrates with DT via compatible strings and properties `tx-fifo-depth` or `tx-mailbox-count`, `rx-fifo-depth`, and optional `xlnx,has-ecc`. It registers as a platform driver named `xilinx_can`, exposes CAN bittiming and CAN FD data bittiming to SocketCAN, uses the netdev TX queue/echo mechanism, and reports hardware error transitions through CAN error frames.

## Risks
TX FIFO accounting is delicate because TXOK does not identify how many frames completed; the implementation caps usable FIFO depth and uses TXFEMP when available. Endianness detection assumes the status register equals configuration mode under little endian before switching to big endian. CAN FD mailbox mode serializes TX to preserve ordering even if hardware supports multiple mailboxes. ECC stats intentionally accept a small race between reading and resetting saturating hardware counters. NAPI weight comes directly from `rx-fifo-depth`, so incorrect DT data can affect polling behavior.

## Test/build signals
Build coverage requires the platform driver to compile with CAN, platform, clock, reset, PM, and PHY APIs enabled. Runtime smoke signals include successful `register_candev`, correct bitrate programming in config mode, TX queue wake/stop balance under FIFO and mailbox modes, RX NAPI draining until empty, CAN error frame generation for bus-off/arbitration/error/overflow, and visible ethtool ECC counters when `xlnx,has-ecc` is present.
