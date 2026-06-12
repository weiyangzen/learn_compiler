# Research: sources/linux/net/devlink/health.c

## Purpose
`health.c` implements devlink health reporters and formatted diagnostic messages. It lets drivers create device or port reporters, report errors, optionally auto-dump diagnostics, optionally auto-recover, expose reporter state through netlink, and stream diagnostic dumps to userspace.

## Important APIs/Data Structures
`struct devlink_health_reporter` stores reporter ops, private data, owning devlink/port, dump message, graceful and burst recovery periods, auto-recover/auto-dump flags, health state, dump timestamps, and error/recovery counters. `struct devlink_fmsg` stores a list of formatted message items and first-error state; `struct devlink_fmsg_item` stores one nested marker, name, or typed value.

Exported reporter APIs include `devlink_health_reporter_priv()`, `devl_port_health_reporter_create()`, `devlink_port_health_reporter_create()`, `devl_health_reporter_create()`, `devlink_health_reporter_create()`, `devl_health_reporter_destroy()`, `devlink_health_reporter_destroy()`, `devlink_health_report()`, `devlink_health_reporter_recovery_done()`, and `devlink_health_reporter_state_update()`.

Formatted-message APIs include object/pair/array/binary nest helpers, typed value pair helpers, `devlink_fmsg_binary_put()`, `devlink_fmsg_dump_skb()`, and scalar/string put helpers.

## Control Flow
Reporter creation validates ops consistency, initializes defaults from ops, and inserts the reporter into either the devlink reporter list or a port reporter list. Netlink get/dump resolves reporters by name and optional port index, serializes state, counters, recovery settings, dump timestamps, and auto flags.

`devlink_health_report()` logs a tracepoint, increments error count, marks state error, notifies listeners, checks burst/graceful-period abort rules, optionally captures a dump under the devlink lock, and optionally runs recovery. Recovery calls the driver `recover()` op, updates recovery counters and state, and sends a recovery notification.

Dump and diagnose paths allocate `devlink_fmsg`, wrap driver output in an object nest, and stream it as multipart generic netlink output. Stored dumps are protected against trampling during dump iteration with dump timestamp checks. FMSG helpers append typed items to an in-memory list and later serialize as many items as fit into each skb.

## Dependencies
The file depends on generic netlink, devlink internals, port lookup, trace events, jiffies/ktime, skb inspection helpers, list management, and driver-supplied `struct devlink_health_reporter_ops`.

## Integration Points
Drivers create reporters for device-wide or per-port health domains and call `devlink_health_report()` on errors. Userspace configures reporter auto behavior, triggers recover/test/diagnose/dump-clear, and retrieves dumps through devlink generic netlink commands. Port reporters integrate with devlink port lookup and notification filtering.

## Risks
Reporter state is shared between driver error paths and netlink operations, so lock coverage is important when dumps are created or cleared. Auto-recovery burst logic can suppress recovery after repeated failures, which drivers and userspace must interpret correctly. FMSG nesting and binary-mode rules are stateful; mismatched start/end calls set persistent errors. Stored dump iteration can return `-EAGAIN` if another dump replaces the saved data. This source copy has duplicated declarations/assignments in places, making build warnings a key signal.

## Test/Build Signals
Tests should cover reporter create duplicate rejection, get/dump for device and port reporters, auto-recover and burst-period behavior, auto-dump and dump-clear, diagnose streaming over multiple skbs, malformed FMSG binary nesting, health test op dispatch, skb diagnostic output, and lockdep/KASAN around destroy while dumps exist.
