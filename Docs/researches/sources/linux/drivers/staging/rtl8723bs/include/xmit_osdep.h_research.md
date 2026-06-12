# Research: sources/linux/drivers/staging/rtl8723bs/include/xmit_osdep.h

## Purpose
`xmit_osdep.h` declares the Linux OS-dependent transmit interface for rtl8723bs. It bridges kernel `sk_buff` packets and netdevice transmit entry points to the driver's internal xmit buffers, packet-file reader helpers, completion callbacks, and scheduling hooks.

## Important APIs/Data Structures
- `struct pkt_file` wraps an `sk_buff` with cursor state: total packet length, remaining length, buffer start, current address, and current buffer pointer.
- `NR_XMITFRAME` sets the transmit frame pool size to 256 and is used by Linux transmit flow-control code.
- `_rtw_xmit_entry()` and `rtw_xmit_entry()` are the internal and netdevice-facing packet transmit entry points.
- `rtw_os_xmit_schedule()` wakes the driver transmit worker when pending buffers exist.
- `rtw_os_xmit_resource_alloc()` and `rtw_os_xmit_resource_free()` allocate/free OS-backed xmit buffer memory.
- `rtw_remainder_len()`, `_rtw_open_pktfile()`, `_rtw_pktfile_read()`, and `rtw_endofpktfile()` implement cursor-style reads from an skb.
- `rtw_os_pkt_complete()` and `rtw_os_xmit_complete()` release transmitted packets and wake netdev queues.

## Control Flow
The header is declarative. Runtime flow is implemented in `xmit_linux.c`: netdevice transmit calls enter `rtw_xmit_entry()`, which delegates to `_rtw_xmit_entry()`. The entry path may stop queues, multicast-to-unicast clone packets in AP mode, then calls core `rtw_xmit()`. Completion paths call `rtw_os_pkt_complete()` to wake subqueues and free the skb.

## Dependencies
The declarations depend on Linux networking types (`struct sk_buff`, `struct net_device`, `netdev_tx_t`) and rtl8723bs types (`struct adapter`, `struct xmit_buf`, `struct xmit_frame`, and transmit attributes). Buffer cursor fields use `__kernel_size_t`, `u8`, and `u32`.

## Integration Points
`os_intfs.c` installs `rtw_xmit_entry()` into `struct net_device_ops.ndo_start_xmit`. `xmit_linux.c` provides the implementations declared here. Core transmit and HAL-SDIO transmit paths call the allocation, completion, and scheduling helpers to coordinate Linux memory ownership with driver queues.

## Risks
- `struct pkt_file` cursor arithmetic assumes skb data layout and lengths remain stable while reading.
- `NR_XMITFRAME` drives flow-control thresholds; changes affect both allocation pressure and netdev queue stop/wake behavior.
- Callers must pair resource allocation/free and packet completion paths correctly to avoid skb leaks or double frees.
- These prototypes do not express locking requirements around pending queues or xmit frame ownership.

## Test/Build Signals
- Build coverage should catch prototype drift between this header and `xmit_linux.c`.
- Packet transmission tests should cover normal STA transmit, AP multicast-to-unicast conversion, queue stop/wake behavior, and dropped packets.
- Packet-file helper tests should validate partial reads, exact-length reads, end-of-packet behavior, and out-of-range reads returning errors.
- Leak detection during transmit stress is useful because this layer owns skb and xmit buffer lifetime transitions.
