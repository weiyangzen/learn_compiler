# Research: sources/linux/drivers/net/ethernet/cavium/thunder/nic.h

## Purpose

This header defines shared Cavium Thunder NIC PF/VF constants, VF runtime state, statistics structures, mailbox protocol messages, and VF-facing function declarations.

## Important APIs/Data Structures

- PCI IDs, BAR indexes, SR-IOV limits, interrupt vector IDs, interrupt bit masks, MTU/frame-size limits, and queue timeout constants define the hardware envelope.
- `struct nicvf` is the VF netdev private state, including PCI/MMIO state, queue set pointers, XDP, receive-buffer refill state, secondary queue sets, link information, RSS/PFC/PTP state, work items, stats, NAPI contexts, MSI-X data, and mailbox state.
- `struct nicvf_hw_stats`, `struct nicvf_drv_stats`, and `struct bgx_stats` storage support ethtool and netdev statistics.
- `union nic_mbx` overlays all PF/VF mailbox message formats into the 16-byte shared mailbox payload.
- Inline helpers identify NUMA node and Thunder pass1/pass2 silicon from PCI details.

## Control Flow

- VF drivers use `struct nicvf` as the control object for open/stop, queue configuration, mailbox exchange, RSS, stats, timestamping, and reset work.
- VF-to-PF mailbox messages use the `msg` byte to select one of the structs inside `union nic_mbx`; PF replies with ready, ACK/NACK, link, stats, or configuration data.
- Secondary queue set support lets a primary VF request extra qsets and connect them back through mailbox pointer messages.
- Silicon helper predicates gate errata workarounds and feature support in PF and VF code.

## Dependencies

- Uses Linux netdevice, interrupt, PCI, BPF/XDP, workqueue, tasklet, NAPI, mutex, spinlock, cpumask, and percpu stats primitives.
- Includes `thunder_bgx.h` for physical link/BGX definitions and stats counts.
- Function declarations depend on VF implementation files such as `nicvf_main.c`, `nicvf_queues.c`, and `nicvf_ethtool.c`.

## Integration Points

- `nic_main.c` uses mailbox message definitions and silicon helpers while serving VF requests from the PF.
- `nicvf_ethtool.c` consumes stats, RSS, PFC, timestamp, and queue fields from `struct nicvf`.
- Queue-management code uses queue count limits and interrupt masks from this header.
- BGX integration supplies MAC address, link status, pause frame, multicast filter, and timestamping services via PF mailbox commands.

## Risks

- `union nic_mbx` must stay within 16 bytes for the two 64-bit hardware mailbox registers; `nic_main.c` enforces this with `BUILD_BUG_ON`.
- Bitfield and packed mailbox interpretation must be consistent across PF and VF code and across endianness.
- `struct nicvf` contains several asynchronous work contexts; mailbox, reset, RX-mode, and refill paths require careful locking.
- Pass1/pass2 detection by PCI revision/subsystem controls errata behavior, so incorrect IDs can enable unsupported features.

## Test/Build Signals

- Build signal: PF and VF objects must agree on mailbox struct sizes and constants.
- Runtime signal: VF ready handshake, ACK/NACK mailbox flow, link updates, stats retrieval, and secondary qset allocation validate shared contracts.
- Failure signal: mailbox timeout, invalid message handling, or ethtool stats layout mismatch point to contract drift in this header.
