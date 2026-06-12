# Research: sources/linux/net/devlink/trap.c

## Purpose
This file implements the devlink packet trap control plane: trap, trap group, and trap policer registration; generic netlink get/set/dump handlers; runtime packet trap reporting; and notification emission. It lets switch/NIC drivers expose hardware drop, exception, and control-plane packet traps through devlink, including configurable actions, group policers, per-trap statistics, and drop monitor tracepoint integration.

## Important APIs and Data Structures
The file-private runtime objects are `struct devlink_trap_item`, `struct devlink_trap_group_item`, and `struct devlink_trap_policer_item`. They wrap immutable driver-provided `struct devlink_trap`, `struct devlink_trap_group`, and `struct devlink_trap_policer` descriptions with mutable action/rate/burst state, list linkage, per-CPU `struct devlink_stats`, and driver-private trap context.

Important exported APIs include `devl_traps_register()`, `devlink_traps_register()`, `devl_traps_unregister()`, `devlink_traps_unregister()`, `devlink_trap_report()`, `devlink_trap_ctx_priv()`, `devl_trap_groups_register()`, `devlink_trap_groups_register()`, `devl_trap_policers_register()`, and `devl_trap_policers_unregister()`. Netlink entry points include `devlink_nl_trap_get_doit()`, `devlink_nl_trap_set_doit()`, trap group get/set handlers, and trap policer get/set handlers.

Generic trap and group catalogs are encoded in `devlink_trap_generic[]` and `devlink_trap_group_generic[]`. They enforce stable generic IDs, names, and types.

## Control Flow
Registration validates each object, allocates wrapper state, links traps to their initial group by ID, links groups to initial policers by ID, calls optional driver init hooks, adds the object to the matching devlink list, and sends devlink notifications when the devlink instance is registered. On partial failure, already-registered objects are unwound in reverse order.

Netlink get and dump handlers walk the devlink lists, fill nested attributes, include per-CPU stats, and optionally fetch hardware drop counters through driver ops. Set handlers validate requested actions or policer limits, call driver callbacks, then update cached mutable state. Group action changes use `trap_group_action_set` if present, otherwise they iterate member traps and set each one.

`devlink_trap_report()` is the runtime data path hook. It updates per-trap and per-group per-CPU packet/byte counters, prepares optional metadata for the input devlink port and flow-action cookie, and emits `trace_devlink_trap_report` only when the tracepoint is enabled.

## Dependencies
The file depends on devlink internals from `devl_internal.h`, generic netlink helpers, netlink attributes, RCU synchronization, per-CPU stats helpers, and `trace/events/devlink.h`. Driver behavior enters through `devlink->ops` methods such as `trap_init`, `trap_action_set`, `trap_group_set`, `trap_policer_set`, and counter getters.

## Integration Points
Drivers call the exported registration APIs after allocating/configuring devlink and provide trap/group/policer arrays. User space reaches these objects through devlink generic netlink commands. Drop monitor and tracing integrate through `devlink_trap_report()`. Devlink core notification helpers advertise trap additions/removals to listeners.

## Risks
Trap registration requires groups and policers to already exist when referenced by ID; wrong registration order produces warnings or `-EINVAL`. Non-drop traps intentionally ignore action changes with an extack message, which can surprise callers expecting strict failure. Policer changes are only bounded by the declared min/max values, so driver-provided limits must be correct. Unregister disables traps and waits for an RCU grace period; missing driver synchronization outside that contract could still expose stale trap contexts.

## Test and Build Signals
Build coverage requires `CONFIG_NET_DEVLINK` users with trap-capable drivers. Runtime signals include successful devlink trap/group/policer dumps, extack messages for invalid names/actions/ranges, tracepoint output from `devlink_trap_report`, and correct cleanup under driver unload. Per-CPU stats and drop counters can be inspected through devlink netlink output.
