# Research: sources/linux/drivers/net/ethernet/cisco/enic/vnic_stats.h

## Purpose
This header defines the firmware-populated ENIC/vNIC statistics block for transmit and receive counters.

## Important APIs/Data Structures
- `struct vnic_tx_stats` contains frame/byte counters, drops, errors, TSO, and reserved fields.
- `struct vnic_rx_stats` contains frame/byte counters, drop/no-buffer/error/RSS/CRC and frame-size bucket counters.
- `struct vnic_gen_stats` currently declares a DMA map error counter but is not embedded in `struct vnic_stats` here.
- `struct vnic_stats` groups TX and RX stats for `CMD_STATS_DUMP`.

## Control Flow
No executable flow exists. `vnic_dev_stats_dump()` allocates this structure in coherent memory and asks firmware to fill it.

## Dependencies
Uses fixed-width integer types and firmware's stats DMA ABI.

## Integration Points
Consumed by ENIC ethtool/statistics paths through `vnic_dev_stats_dump()`.

## Risks
Field order and reserved space are ABI-sensitive. The standalone `vnic_gen_stats` can mislead maintainers because it is not part of the current dumped `struct vnic_stats` layout.

## Test/Build Signals
Build validates stats consumers. Runtime ethtool/stat dumps and sane monotonically increasing counters are the useful signals.
