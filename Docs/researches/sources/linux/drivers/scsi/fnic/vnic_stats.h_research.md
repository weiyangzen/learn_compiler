# Research: sources/linux/drivers/scsi/fnic/vnic_stats.h

## Purpose
This header defines the firmware-populated vNIC Ethernet transmit and receive statistics layout.

## Important APIs/Data Structures
`struct vnic_tx_stats` includes frame/byte counters by unicast/multicast/broadcast, drops, errors, TSO count, and reserved expansion space. `struct vnic_rx_stats` includes total and successful frames/bytes, drops/no-buffer/errors, RSS and CRC counters, frame-size buckets, and reserved space. `struct vnic_stats` groups TX and RX sections.

## Control Flow
`vnic_dev_stats_dump()` allocates a coherent `struct vnic_stats` and asks firmware to DMA statistics into it with `CMD_STATS_DUMP`. Consumers read the fields after command completion.

## Dependencies
The layout is firmware ABI and is used by `vnic_dev.c` plus higher-level FNIC/ENIC-style stats reporting.

## Integration Points
FNIC management and diagnostics can use this alongside FNIC-specific stats formatted in `fnic_trace.c`.

## Risks
Field order and size must remain synchronized with firmware. Reserved fields preserve layout but do not guarantee compatibility if repurposed without coordinated consumers.

## Test/Build Signals
Builds validate struct size users. Runtime signals are successful stats dump commands and sane monotonic counter values under traffic.
