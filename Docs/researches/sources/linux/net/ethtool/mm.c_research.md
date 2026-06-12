# Research: sources/linux/net/ethtool/mm.c

## Purpose
`mm.c` implements MAC Merge layer netlink GET/SET support and provides a generic software verification state machine for drivers that lack hardware frame preemption verification. It reports and configures pMAC/TX/verification state, optional MAC Merge statistics, and exports helper APIs for driver integration.

## Important APIs/Data Structures
- `struct mm_reply_data` contains `struct ethtool_mm_state` and `struct ethtool_mm_stats`.
- `ethnl_mm_get_policy` and `ethnl_mm_set_policy` define MM netlink attributes and ranges.
- `mm_prepare_data()`, `mm_reply_size()`, `mm_fill_reply()`, and `ethnl_set_mm()` implement the netlink request ops.
- `__ethtool_dev_mm_supported()` and `ethtool_dev_mm_supported()` expose support detection.
- The software verification API centers on `struct ethtool_mmsv`, with exported functions `ethtool_mmsv_init()`, `ethtool_mmsv_stop()`, `ethtool_mmsv_link_state_handle()`, `ethtool_mmsv_event_handle()`, `ethtool_mmsv_get_mm()`, and `ethtool_mmsv_set_mm()`.
- The state machine uses a timer, spinlock, verification retry count, verification status constants, and driver callbacks in `struct ethtool_mmsv_ops`.

## Control Flow
For netlink GET, the prepare callback checks `get_mm`, initializes stats, begins ethtool ops, calls `get_mm`, and optionally calls `get_mm_stats` when `ETHTOOL_FLAG_STATS` is set. The reply emits administrative and operational MM state plus optional stats.

For SET, the handler reads current state, converts it to mutable `struct ethtool_mm_cfg`, updates requested fields, rejects no-op requests, validates `verify_time` against the device maximum, enforces `verify_enabled => tx_enabled` and `tx_enabled => pmac_enabled`, then calls `set_mm()`.

The software verification path starts disabled. Configuration changes stop any active timer, update administrative state, and either configure pMAC/TX immediately when verification is disabled or start a retrying verification timer when enabled and the interface is running. Link-up enables pMAC and restarts verification; link-down disables pMAC/TX and resets verification status. Interrupt-context events respond to partner verify packets and mark local verification progress or success.

## Dependencies
This file depends on the ethtool netlink common layer, driver `ethtool_ops->get_mm`, `set_mm`, and optional `get_mm_stats`, plus timer and spinlock primitives. The software verification helpers depend on drivers supplying `configure_tx`, `configure_pmac`, and `send_mpacket` callbacks where supported.

## Integration Points
`ethnl_mm_request_ops` is registered by `netlink.c` for `ETHTOOL_MSG_MM_GET`, `SET`, and notifications. `pause.c` calls `__ethtool_dev_mm_supported()` when requesting eMAC or pMAC pause statistics. Drivers can use the exported `ethtool_mmsv_*` helpers to implement their own `get_mm`/`set_mm` methods and link/event plumbing.

## Risks
The MM state machine spans timer context, interrupt context, and task context, so locking and timer shutdown are critical. Verification retry underflow is avoided by switch logic but status transitions must match driver events. SET validation enforces core invariants, but device-specific constraints still rely on driver `set_mm`. Stats are optional and fields with `ETHTOOL_STAT_NOT_SET` are omitted.

## Test/Build Signals
Build signals include exported GPL symbols and netlink request ops references. Tests should cover unsupported devices, GET with and without stats, SET no-op, invalid verify time, verification without TX, TX without pMAC, software verification success/failure paths, link down reset behavior, and pause-stat source requests that depend on MAC Merge support.
