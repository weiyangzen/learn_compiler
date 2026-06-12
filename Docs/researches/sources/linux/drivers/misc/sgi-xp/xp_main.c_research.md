# Research: sources/linux/drivers/misc/sgi-xp/xp_main.c

## Purpose

This file implements the XP base module. It exports global platform hooks, manages XPC channel registrations, provides the stable client-facing connect/disconnect API, and initializes UV-specific XP support when running on UV hardware.

## Important APIs/Data Structures

- Exported globals include `xp_max_npartitions`, `xp_partition_id`, `xp_region_size`, platform function pointers, `xpc_registrations[]`, and `xpc_interface`.
- `xpc_set_interface()` and `xpc_clear_interface()` are called by XPC to publish or remove active messaging callbacks.
- `xpc_connect()` registers a channel callback, queue sizing, key, and kthread limits.
- `xpc_disconnect()` unregisters a channel and asks XPC to tear down active connections.
- `xp_init()` initializes registration mutexes and calls `xp_init_uv()` on UV systems; `xp_exit()` calls `xp_exit_uv()`.

## Control Flow

At module init, each registration mutex is initialized and UV platform hooks are installed if applicable. A client calling `xpc_connect()` validates payload size, locks the channel registration, rejects duplicate registrations, stores the requested parameters, unlocks, and invokes `xpc_interface.connect()` if XPC is already loaded. Disconnect clears the registration under the same mutex, calls `xpc_interface.disconnect()` if present, and returns only after XPC has handled teardown.

## Dependencies

The file depends on Linux module/device support and `xp.h`. Its UV behavior depends on `is_uv_system()` and `xp_init_uv()`/`xp_exit_uv()` from `xp_uv.c`.

## Integration Points

XP clients link against exported symbols from this file. XPC uses `xpc_registrations[]` while establishing channels and installs its implementation through `xpc_set_interface()` in `xpc_main.c`. The UV implementation fills the platform hooks used by XPC partition and reserved-page code.

## Risks

Registration state is global per channel, so only one client can own a channel at a time. The interface table can be NULL when XPC is not loaded, meaning registration may succeed before actual connections exist. `xpc_disconnect()` intentionally waits while holding the registration mutex across the XPC disconnect call, so XPC-side code must avoid callback paths that deadlock on that mutex.

## Test/Build Signals

Build signals include exported GPL symbols resolving for XPC and clients. Runtime signals include successful mutex initialization, expected `xpAlreadyRegistered` and `xpPayloadTooBig` responses, XPC being notified on late connect/disconnect, and UV globals populated after `xp_init_uv()`.
