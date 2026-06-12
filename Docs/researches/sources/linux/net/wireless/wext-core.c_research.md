# Research: sources/linux/net/wireless/wext-core.c

## Purpose

`wext-core.c` implements the core Wireless Extensions ioctl and event compatibility layer. It translates legacy `SIOCIW*` requests into driver or cfg80211 WEXT handlers, marshals variable-length `iw_point` data between user space and kernel space, emits rtnetlink wireless events, and provides helpers for building WEXT scan/result event streams.

## Important APIs/Data Structures

- `standard_ioctl[]` and `standard_event[]` describe known WEXT command/event payload types, token sizes, bounds, and event/dump/restrict flags.
- `wireless_send_event()` builds `RTM_NEWLINK` messages with `IFLA_WIRELESS` payloads and queues them per network namespace.
- `get_wireless_stats()` selects driver `wireless_handlers` or cfg80211 WEXT stats callbacks.
- `wext_handle_ioctl()` and `compat_wext_handle_ioctl()` are the native and compat ioctl entry points.
- `iwe_stream_add_event()`, `iwe_stream_add_point()`, and `iwe_stream_add_value()` are exported stream-building helpers.

## Control Flow

The ioctl path copies an `iwreq` from user space, checks permissions, loads the named device, takes RTNL, finds a matching standard or private handler, validates payload layout from `standard_ioctl[]`, copies `iw_point` payloads into a temporary buffer, invokes the handler, copies GET results back, and emits change events when requested. `-EIWCOMMIT` triggers the legacy commit handler. The event path validates command metadata, constructs native and optional compat events, queues them on `net->wext_nlevents`, and schedules work that flushes events through `rtnl_notify()`.

## Dependencies

The file depends on netdevice lookup/lifetime rules, RTNL locking, rtnetlink/netlink attribute construction, `struct iw_handler_def`, cfg80211 WEXT compatibility hooks, per-net operations, workqueues, uaccess helpers, and compat pointer translation when `CONFIG_COMPAT` is enabled.

## Integration Points

It is called from the generic network ioctl path for WEXT commands. Drivers expose handlers via `dev->wireless_handlers`; cfg80211 exposes compatibility handlers through `wiphy->wext`. `/proc/net/wireless` uses `get_wireless_stats()`. Event consumers receive `IFLA_WIRELESS` attributes on the rtnetlink link multicast group.

## Risks

The main risks are legacy ABI layout differences, especially `iw_point` padding in compat mode, incorrect token bounds causing leaks or truncation, ESSID off-by-one compatibility handling, and exposing restricted payloads in events. The file also intentionally rejects WEXT on MLO or disabled-WEXT wiphys, so old tools may fail on newer Wi-Fi hardware.

## Test/Build Signals

Build coverage depends on `CONFIG_WIRELESS_EXT`, `CONFIG_WEXT_PRIV`, `CONFIG_CFG80211_WEXT`, and `CONFIG_COMPAT`. Runtime signals include `iwconfig`/legacy ioctl behavior, rtnetlink wireless events, warning-once messages for cfg80211 WEXT use, and compat ioctl/event tests on 32-bit user space over a 64-bit kernel.
