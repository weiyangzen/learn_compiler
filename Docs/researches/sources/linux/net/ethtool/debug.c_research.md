# Research: sources/linux/net/ethtool/debug.c

## Purpose
This file implements ethtool netlink get/set support for a network device's driver message-level debug mask.

## Important APIs and Data Structures
Local structures are `debug_req_info` and `debug_reply_data`, carrying a `u32 msg_mask`. Public objects are `ethnl_debug_get_policy`, `ethnl_debug_set_policy`, and `ethnl_debug_request_ops`. The handler uses `netif_msg_class_names` and bitset helpers to expose named debug classes.

## Control Flow
GET requires `dev->ethtool_ops->get_msglevel`, calls it under `ethnl_ops_begin()`, sizes the bitset using compact or verbose mode from request flags, and emits `ETHTOOL_A_DEBUG_MSGMASK`. SET validates both get and set operations, reads the current mask, applies the requested bitset through `ethnl_update_bitset32()`, returns on no-op, and otherwise calls `set_msglevel()`.

## Dependencies
The file depends on `bitset.h`, `common.h`, `netlink.h`, driver message-level ethtool ops, and netlink attribute validation.

## Integration Points
It integrates the legacy driver debug mask with ethtool's generic netlink request framework. User-space named bits are backed by `netif_msg_class_names` from `common.c`.

## Risks
The debug mask has only `NETIF_MSG_CLASS_COUNT` valid bits; bitset parsing must reject names/indices outside that range. Drivers that implement only one of get/set are rejected for SET. No notification should be sent for no-op updates.

## Test and Build Signals
Build coverage comes through `debug.o` in `ethtool_nl.o`. Runtime signals include `DEBUG_GET` returning named bitsets, `DEBUG_SET` accepting compact and verbose requests, and extack errors for invalid bit names.
