# Research: sources/linux/drivers/net/usb/usbnet.c

## Purpose

`usbnet.c` is the shared USB network driver framework used by many USB Ethernet, point-to-point, WLAN, WWAN, and protocol-specific minidrivers. It owns the generic `net_device` lifecycle, USB endpoint discovery, RX/TX URB queueing, deferred error recovery, runtime power management, suspend/resume, ethtool helpers, control-message helpers, and exported symbols that minidrivers use through `struct driver_info`.

The file intentionally separates common USB transport mechanics from device-specific framing or control protocols. Minidrivers provide callbacks such as `bind`, `unbind`, `rx_fixup`, `tx_fixup`, `status`, `check_connect`, `link_reset`, `set_rx_mode`, `manage_power`, and `recover`; this framework handles registration and normal packet movement around those hooks.

## Important APIs and Data Structures

- `struct usbnet` is the main per-device private object stored in `netdev_priv(net)`. This file initializes and uses its USB device/interface pointers, endpoint pipes, interrupt URB, RX/TX/done queues, paused-RX queue, deferred TX anchor, timers, work items, wait queue, runtime-PM state, MII state, message level, MTU/URB sizing, and event flags.
- `struct driver_info` is the minidriver contract. Its flags select naming and framing behavior, while callbacks customize binding, packet fixups, link handling, status interrupt processing, power management, and recovery.
- `struct skb_data`, stored in `skb->cb`, links an skb to its URB, owning `usbnet`, packet accounting, length, and current `enum skb_state`.
- `usbnet_get_endpoints()` scans interface altsettings for bulk IN/OUT endpoints and optional interrupt IN status endpoint, switches altsetting when needed, and stores pipe handles in `dev->in`, `dev->out`, and `dev->status`.
- `usbnet_get_ethernet_addr()` reads a USB string descriptor, decodes a 12-character hex MAC address, and sets `net->dev_addr`.
- `usbnet_open()`, `usbnet_stop()`, `usbnet_start_xmit()`, `usbnet_tx_timeout()`, and `usbnet_change_mtu()` implement the core `net_device_ops`.
- `usbnet_suspend()` and `usbnet_resume()` implement generic USB PM behavior, including queued TX URBs while the device is asleep.
- `usbnet_read_cmd()`, `usbnet_write_cmd()`, `_nopm` variants, and `usbnet_write_cmd_async()` provide common USB control-transfer helpers for minidrivers.
- Exported helpers include endpoint discovery, status interrupt start/stop, RX pause/resume/purge, queue sizing, link/PM helpers, MII ethtool helpers, control-message helpers, and `usbnet_probe()`/`usbnet_disconnect()`.

## Control Flow

Probe begins in `usbnet_probe()`. The function enables interface runtime PM support when needed, allocates an Ethernet netdev, initializes queues, work items, timers, locks, default MTU sizing, netdev ops, and ethtool ops, then delegates endpoint and device setup to `driver_info->bind`, static endpoint numbers, or `usbnet_get_endpoints()`. It initializes the status interrupt URB when present, fills defaults such as `rx_urb_size`, `maxpacket`, random MAC address, device type, queue lengths, optional padding byte storage for DMA scatter-gather short-packet handling, and finally calls `register_netdev()`.

Open in `usbnet_open()` obtains an autopm reference, optionally resets the minidriver, recomputes queue lengths, checks link presence, starts the interrupt status URB, marks `EVENT_DEV_OPEN`, starts the netif queue, resets RX error-rate counters, queues bottom-half work to post RX URBs, and enables minidriver power management if supplied.

RX submission uses `rx_alloc_submit()` and `rx_submit()`. An skb is allocated with normal IP alignment unless `EVENT_NO_IP_ALIGN` is set, an URB is filled for the bulk IN pipe, and the skb is queued on `dev->rxq` if `usb_submit_urb()` succeeds. `rx_complete()` classifies completion status, handles stalls, disconnect/shutdown, transient controller errors, overflows, throttling, and high packet-error ratios, then moves the skb to `dev->done` via `defer_bh()`. `usbnet_bh()` consumes `dev->done`, runs `rx_process()`, invokes minidriver `rx_fixup` when present, validates Ethernet length, and returns packets through `usbnet_skb_return()`.

TX starts in `usbnet_start_xmit()`. It timestamps the skb, lets a minidriver rewrite or aggregate it through `tx_fixup`, allocates an URB, optionally builds a scatter-gather list, handles zero-length-packet or one-byte padding semantics, records packet accounting, takes an async runtime-PM reference, and submits the URB unless the device is asleep. Completion in `tx_complete()` updates per-CPU TX stats on success, handles stalls or transient errors on failure, drops the runtime-PM reference, and defers final cleanup to `usbnet_bh()`.

Deferred recovery runs in `usbnet_deferred_kevent()`. It clears halted TX/RX pipes in process context, retries RX after memory pressure, runs `link_reset`, handles link carrier changes, and invokes minidriver multicast/RX-mode updates. The timer/work based `usbnet_bh()` also keeps RX queues filled, wakes TX queues when below thresholds, clears temporary RX kill state, and wakes teardown waiters.

Stop, disconnect, and PM paths are explicit. `usbnet_stop()` clears open state, stops queues, calls minidriver `stop`, terminates URBs unless avoided by flags, stops status interrupts, purges paused RX, cancels timers/work, resets queue accounting, and releases PM references. `usbnet_disconnect()` unregisters the netdev, drains deferred anchored URBs, calls minidriver `unbind`, kills/frees the interrupt URB, frees padding storage, and releases the netdev. Suspend detaches the netdev, terminates URBs, and kills status URBs; resume restarts status URBs, submits anchored TX URBs, clears asleep state, refills RX, wakes TX queues, and reconciles idle-report PM state.

## Dependencies

This file depends on Linux USB core APIs for descriptors, pipes, URBs, anchors, control messages, autosuspend, and interface altsetting; Linux netdevice and Ethernet APIs for registration, stats, MTU, queues, carrier state, and packet delivery; ethtool and MII helpers for link settings; skb allocation and queue APIs; workqueue/timer/waitqueue primitives; per-CPU software netstats; and runtime PM.

It also depends on definitions from `<linux/usb/usbnet.h>`, including `struct usbnet`, `struct driver_info`, event flag numbers, skb state definitions, framing flags, and helper macros. The file exports many symbols with `EXPORT_SYMBOL_GPL`, so minidrivers are build-time and runtime consumers of this framework.

## Integration Points

- USB minidrivers integrate by setting `usb_driver.probe = usbnet_probe`, `disconnect = usbnet_disconnect`, and usually `suspend`/`resume` to the generic helpers.
- Minidrivers pass a `struct driver_info` through `usb_device_id.driver_info`; `usbnet_probe()` interprets that pointer as the behavior contract.
- The network stack enters through `usbnet_netdev_ops` and default `usbnet_ethtool_ops`.
- Minidrivers can override `net->ethtool_ops` in `bind()` and can use exported control helpers to configure hardware.
- Link state changes are funneled through `usbnet_link_change()` and then handled asynchronously by `usbnet_deferred_kevent()`.
- Runtime PM integration is split between generic references in open/TX/control paths and optional minidriver `manage_power`.
- `usbnet_skb_return()` is the common RX handoff to the network stack and is also exposed for minidrivers that split or assemble packets.

## Risks

- Queue and URB lifetime handling is highly concurrent: completions, unlink operations, bottom-half work, timer callbacks, stop, suspend, and disconnect all interact. The code uses queue locks, URB references around `usb_unlink_urb()`, wait queues, and cancellation, but regressions here can become use-after-free, leaks, or hangs.
- Runtime PM reference balance is delicate. TX submission, deferred TX during sleep, open/stop, control messages, idle reporting, and minidriver `manage_power` must agree on when references are held or released.
- Packet sizing has USB-specific edge cases. MTUs producing exact multiples of endpoint maxpacket are rejected in `usbnet_change_mtu()` to avoid unwanted ZLP reads, while TX may add a byte or request `URB_ZERO_PACKET` depending on flags.
- Minidriver fixups are trusted to preserve accounting semantics when using multi-packet or assemble modes. Incorrect `rx_fixup`/`tx_fixup` behavior can drop packets, miscount stats, or produce invalid framing.
- Deferred event flags can coalesce and reschedule work. The code logs when scheduling may have been dropped, so missed event transitions or stale flags can affect recovery.
- The high RX error-rate kill switch temporarily blocks further RX allocation. It reduces fault storms but can mask edge cases if recovery work is not scheduled correctly.
- Status interrupt handling assumes `dev->status` is valid when the minidriver supplies a `status` callback; bind code must set endpoints consistently.

## Test and Build Signals

- Build coverage should include this file with consumers that use generic endpoint discovery, static endpoint metadata, status interrupt URBs, MII ethtool helpers, async control writes, runtime PM, suspend/resume, scatter-gather TX, and minidriver fixups.
- Compile-time signal: `usbnet_init()` has a `BUILD_BUG_ON` ensuring `struct sk_buff.cb` can hold `struct skb_data`.
- Runtime probe signals include successful `register_netdev()` logging, valid `maxpacket`, valid or randomized MAC address, and correct naming (`usb%d`, `eth%d`, `wlan%d`, or `wwan%d`) based on `driver_info` flags.
- Functional signals include `ip link set <dev> up/down`, MTU changes, ethtool link/settings queries, TX timeout recovery, unplug/disconnect, autosuspend/resume, and carrier changes.
- Stress signals should exercise RX/TX under load, USB endpoint stalls, memory allocation failures, repeated suspend/resume, disconnect during active traffic, and minidriver-specific `rx_fixup`/`tx_fixup` paths.
