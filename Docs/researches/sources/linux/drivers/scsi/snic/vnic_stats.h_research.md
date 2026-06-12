# Research: sources/linux/drivers/scsi/snic/vnic_stats.h

## Purpose
This header defines the vNIC statistics layout shared by snic and vNIC device-command/statistics code. Although snic is a SCSI driver, the underlying Cisco vNIC block exposes Ethernet-style transmit and receive counters, including frame, byte, error, drop, RSS, CRC, TSO, and size-bucket statistics.

## Important APIs/data structures
`struct vnic_tx_stats` contains transmit frame and byte counters split by unicast, multicast, and broadcast, plus drops, errors, TSO, and reserved slots. `struct vnic_rx_stats` contains receive frame and byte counters, drops, no-buffer events, errors, RSS, CRC errors, frame-size buckets, and reserved slots. `struct vnic_stats` groups `tx` and `rx`.

## Control flow
The header has no executable flow. Statistics consumers request or map a `struct vnic_stats` instance, then interpret counters by field. Reserved arrays preserve ABI space for firmware expansion or alignment.

## Dependencies
The header depends on fixed-width kernel integer types. The actual data population depends on device/firmware statistics commands or mapped statistics regions provided elsewhere in the vNIC stack.

## Integration points
The structure is an integration point between snic/vNIC management code and any diagnostic surface that reports hardware traffic. It can be used by devcmd implementations, debug paths, or sysfs/ethtool-like reporting code if available in the surrounding driver.

## Risks
The counters are 64-bit and may be device-endian or DMA-populated depending on the producer; users must know whether conversion or synchronization is required. Reserved fields should not be repurposed without matching firmware support. Interpreting Ethernet counters for an FCoE/SCSI path can be misleading unless the caller documents what the underlying vNIC counts.

## Test/build signals
Build signals are type consistency with code that fetches or prints vNIC statistics. Runtime checks should confirm counters advance under I/O, no-buffer/drop/error counters remain stable under normal load, and repeated reads do not show torn or endian-swapped values.
