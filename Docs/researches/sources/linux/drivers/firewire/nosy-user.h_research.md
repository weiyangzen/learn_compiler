# Research: sources/linux/drivers/firewire/nosy-user.h

## Purpose
This header defines the userspace ABI for the `nosy` PCILynx FireWire snoop driver. It exposes ioctl numbers, the statistics structure returned by the driver, and the byte-level format of captured packets read from the misc character device.

## Important APIs/Data Structures
The user ABI consists of `NOSY_IOC_GET_STATS`, `NOSY_IOC_START`, `NOSY_IOC_STOP`, and `NOSY_IOC_FILTER`. `struct nosy_stats` reports `total_packet_count` and `lost_packet_count` as 32-bit values. The comments define the read record format as a CPU-endian timestamp quadlet, little-endian quadlet-padded packet data, and a little-endian ack quadlet.

## Control Flow
This file has no executable control flow. Its definitions are consumed by userspace and by `nosy.c` to agree on ioctl commands and the shape of statistics copied across the user/kernel boundary.

## Dependencies
It depends only on `linux/ioctl.h` for `_IO`, `_IOR`, and `_IOW`, and on `linux/types.h` for fixed-width UAPI integer types. It is guarded by `__nosy_user_h`.

## Integration Points
`nosy.c` includes this header in its ioctl dispatcher and fills `struct nosy_stats` for `NOSY_IOC_GET_STATS`. Capture tools that open `/dev/nosy` must include or mirror this header to start/stop capture, configure tcode filters, and parse packet records.

## Risks
The ioctl numbering reuses number `2` for both `NOSY_IOC_STOP` and `NOSY_IOC_FILTER`; the direction and encoded size differ, but it is still a fragile ABI shape for tools that inspect only command numbers. Packet data mixes CPU-endian timestamps with little-endian captured data, so readers must not assume one uniform endian format. The ABI exposes 32-bit stats even though the in-kernel counters are `long`, so long-running captures can truncate when copied to userspace.

## Test/Build Signals
Build signals are successful inclusion from both kernel driver code and any userspace capture utility. Runtime signals are correct ioctl dispatch in `nosy_ioctl()`, sane stats values after capture, `read()` records matching the documented timestamp/data/ack layout, and filter masks affecting which packet tcodes appear in the stream.
