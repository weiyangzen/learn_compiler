# Research: sources/linux/drivers/staging/rtl8723bs/os_dep/xmit_linux.c

## Purpose
`xmit_linux.c` implements the Linux-specific rtl8723bs transmit helpers declared by `xmit_osdep.h`. It reads skb data through `pkt_file`, allocates transmit buffers, manages netdev queue wake/stop behavior, completes transmitted packets, schedules transmit workers, and provides the netdevice transmit entry point.

## Important APIs/Data Structures
- `rtw_remainder_len()`, `_rtw_open_pktfile()`, `_rtw_pktfile_read()`, and `rtw_endofpktfile()` expose cursor-style skb reading.
- `rtw_os_xmit_resource_alloc()` allocates aligned xmit buffer backing memory; `rtw_os_xmit_resource_free()` frees it.
- `WMM_XMIT_THRESHOLD` derives a queue threshold from `NR_XMITFRAME`.
- `rtw_os_pkt_complete()` wakes netdev subqueues as needed and frees the skb.
- `rtw_os_xmit_complete()` completes an xmit frame's skb ownership.
- `rtw_os_xmit_schedule()` completes `xmit_comp` when pending xmit buffers exist.
- `rtw_check_xmit_resource()` stops queues when per-AC or global xmit resources are low.
- `rtw_mlcst2unicst()` clones AP multicast/broadcast packets into unicast packets for associated stations.
- `_rtw_xmit_entry()` and `rtw_xmit_entry()` are transmit entry points.

## Control Flow
Packet-file helpers initialize the cursor from skb data, copy requested bytes with `skb_copy_bits()`, and advance length/cursor state. Netdevice transmit calls `rtw_xmit_entry()`, which delegates to `_rtw_xmit_entry()` and always returns `NETDEV_TX_OK`. The internal entry checks adapter availability, throttles queues if resources are low, optionally converts multicast/IPv6 multicast AP traffic into per-station unicast clones, then calls `rtw_xmit()`. Errors increment `tx_drop` and free the skb. Completion wakes stopped queues and frees transmitted skb memory.

## Dependencies
The file depends on Linux skb/netdevice APIs and Realtek types from `drv_types.h`: adapter state, `xmit_priv`, `sta_priv`, station lists, MLME state, queue mapping, `rtw_xmit()`, and AP station lookup helpers. It also uses `rtw_mc2u_disable` from `os_intfs.c`.

## Integration Points
`os_intfs.c` installs `rtw_xmit_entry()` into `net_device_ops`. Core transmit code calls the packet-file and completion helpers while constructing frames. The SDIO transmit thread is woken by `rtw_os_xmit_schedule()` through the `xmit_comp` completion. AP mode station state controls multicast-to-unicast fanout.

## Risks
- Multicast-to-unicast cloning walks associated stations and duplicates skbs under resource pressure; failed clone falls back to normal multicast and increments drops only for clone failures.
- Queue stop/wake logic uses different criteria depending on `wifi_spec`, so WMM behavior can diverge from non-WMM behavior.
- `_rtw_pktfile_read()` returns `-EINVAL` on overread but still relies on skb content remaining valid.
- `rtw_xmit_entry()` always returns `NETDEV_TX_OK`, so failures are counted internally rather than retried by the network stack.

## Test/Build Signals
- Transmit smoke tests should cover normal station traffic, AP mode broadcast/multicast fanout, resource exhaustion, and queue stop/wake thresholds.
- Packet-file tests should cover null destination reads, exact reads, overreads, and fragmented skb data through `skb_copy_bits()`.
- Leak/drop tests should validate skb ownership through success, `rtw_xmit()` failure, and multicast clone failure.
- Build coverage should catch netdevice transmit signature drift.
