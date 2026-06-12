# Research: sources/linux/drivers/net/can/kvaser_pciefd/kvaser_pciefd_core.c

## Purpose
`kvaser_pciefd_core.c` is the PCI driver for Kvaser PCIe CAN/CAN FD boards. It binds PCI IDs for Altera, SmartFusion2, and Xilinx based Kvaser devices, maps the board BAR, configures shared receive DMA, creates one SocketCAN netdevice per hardware channel, and handles transmit, receive, timestamp, error-state, LED, and devlink-port plumbing.

## Important APIs/data structures
The file builds on SocketCAN (`alloc_candev`, `register_candev`, `open_candev`, `can_put_echo_skb`, `can_bus_off`), PCI (`pci_enable_device`, `pci_iomap`, IRQ vectors), DMA (`dmam_alloc_coherent`), netdev BQL helpers, timers, completions, and MMIO accessors. Important local data includes board variant tables (`kvaser_pciefd_driver_data`, address offsets, IRQ masks, DMA-map callbacks), packet layouts (`kvaser_pciefd_rx_packet`, `kvaser_pciefd_tx_packet`), and per-channel state from `kvaser_pciefd.h` such as TX indices, completions, error counters, and controller register base.

## Control flow
Probe allocates a devlink instance, enables PCI, requests BARs, maps registers, reads board identity/frequencies/channel count, sets up DMA buffers, creates channel netdevices, requests IRQs, enables SRB and PCI interrupts, registers CAN devices, and finally registers devlink. Opening a CAN netdevice calls `open_candev()` and `kvaser_pciefd_bus_on()`, which completes any controller flush/reset sequence before enabling TX IRQs and clearing error counters. TX converts a CAN/CAN FD skb into KCAN packet headers and FIFO writes, stores an echo skb indexed by the hardware sequence, and relies on ACK packets to complete BQL and echo accounting. RX IRQs drain DMA buffers, parse size/header/timestamp records, and dispatch data, ACK, status, error, and flush-ACK packets.

## Dependencies
This file depends on `kvaser_pciefd.h` for private structures and devlink declarations, Linux CAN core/dev helpers, PCI, coherent DMA, MMIO, timers, completions, and ethtool timestamp/physical-ID APIs. It also depends on hardware register contracts encoded as constants in this file.

## Integration points
It integrates with SocketCAN through `net_device_ops`, CAN bittiming callbacks, error counter callbacks, and echo skb handling. It integrates with devlink through `kvaser_pciefd_devlink_ops` and per-channel devlink ports implemented in the sibling devlink file. PCI ID matching selects board-specific register offsets, IRQ masks, and DMA address programming.

## Risks
Packet parsing is tightly coupled to hardware-provided sizes and channel IDs; malformed DMA contents can produce `-EIO` and stalled receive processing. TX flow depends on monotonic `tx_idx`/`ack_idx` and correct echo ordering. Flush/reset completions gate open/stop and can time out. DMA map programming differs by FPGA family, so adding a device ID with the wrong variant data can break receive. Error-generation throttling uses a timer to avoid floods; mistakes here can either suppress useful diagnostics or spam error frames.

## Test/build signals
Build requires the Kvaser PCIe FD driver and its header/devlink companion to compile with PCI and CAN enabled. Runtime signals include successful probe logs, registered CAN netdevices, devlink firmware info when firmware version is nonzero, working `ip link set canX up type can bitrate ... dbitrate ... fd on`, TX echo completions, hardware RX timestamps, ethtool identify LED behavior, and clean remove with IRQ/DMA/device teardown.
