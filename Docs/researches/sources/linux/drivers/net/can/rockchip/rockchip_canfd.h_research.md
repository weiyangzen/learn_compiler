# Research: sources/linux/drivers/net/can/rockchip/rockchip_canfd.h

## Purpose
Defines the shared Rockchip CAN FD driver contract: register offsets and bitfields, errata flags, model data, private state, TX FIFO helpers, MMIO accessors, and cross-file function prototypes.

## Important APIs/Data Structures
- Register macros cover mode, command, state, interrupt, bit timing, error code, FIFO, timestamp, acceptance filter, and CAN FD frame memory.
- `enum rkcanfd_model` and `struct rkcanfd_devtype_data` identify supported rk3568 variants and quirks.
- `struct rkcanfd_fifo_header` mirrors the RX FIFO header.
- `struct rkcanfd_stats` stores u64 errata counters.
- `struct rkcanfd_priv` is the main per-netdev state shared by all driver objects.
- Inline helpers provide MMIO reads/writes and TX ring index/free calculations.

## Control Flow
The header has no independent runtime flow, but its inline helpers are used throughout open, IRQ, RX, TX, timestamp, and ethtool paths. The declared prototypes split functionality across the core, RX, TX, timestamp, and ethtool translation units.

## Dependencies
Includes CAN device and RX offload headers, clock/reset, netdevice, skb, timecounter, u64 stats, and MMIO primitives.

## Integration Points
Included by every Rockchip CAN FD source file. It is the ABI between split objects and the single kbuild composite driver.

## Risks
Register definitions encode hardware behavior and errata assumptions. The source notes a datasheet mismatch for timestamp prescale, and the RX data register list contains a duplicated offset for `RKCANFD_REG_FD_RXDATA6`, making future register-table edits sensitive. Any private-struct layout changes affect all split objects.

## Test/Build Signals
Compile coverage of all Rockchip CAN FD objects is the primary signal for prototype and struct consistency. Runtime validation includes reading RTL version, all interrupt/status registers behaving as expected, ethtool stats updates, timestamp conversion, and TX/RX ring accounting.
