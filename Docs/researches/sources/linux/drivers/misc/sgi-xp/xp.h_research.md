# Research: sources/linux/drivers/misc/sgi-xp/xp.h

## Purpose

This header defines the public kernel API and shared contracts for SGI cross-partition services. XP lets kernel clients register logical XPC channels, send messages, receive callbacks, query partition NASIDs, and use platform-specific physical address and remote-copy helpers without directly depending on XPC internals.

## Important APIs/Data Structures

- Partition and message sizing constants include `XP_MAX_NPARTITIONS_UV`, `XPC_MAX_NCHANNELS`, `XPC_MSG_MAX_SIZE`, and `XPC_MSG_SIZE()`.
- `enum xp_retval` is the shared status/reason namespace for connection, messaging, partition, BIOS, GRU, and teardown events.
- `xpc_channel_func` and `xpc_notify_func` define user callback signatures.
- `struct xpc_registration` stores per-channel registration state, queue sizing, callback, key, and kthread limits.
- `struct xpc_interface` is a table of function pointers installed by XPC and called by XP inline wrappers.
- Exported helpers include `xpc_connect()`, `xpc_disconnect()`, `xpc_send()`, `xpc_send_notify()`, `xpc_received()`, and `xpc_partid_to_nasids()`.
- Platform hooks include `xp_pa`, `xp_socket_pa`, `xp_remote_memcpy`, `xp_cpu_to_nasid`, and memory protection function pointers.

## Control Flow

Clients register a channel with `xpc_connect()`, receive `xpConnected` and `xpMsgReceived` callbacks, send payloads with `xpc_send()` or `xpc_send_notify()`, and acknowledge received payloads with `xpc_received()`. The inline wrappers first check whether XPC has installed `xpc_interface`; if not, send/query operations return `xpNotLoaded`.

## Dependencies

The header depends on Linux mutex support and UV platform detection headers when `CONFIG_X86_UV` is set. Implementations live in `xp_main.c`, `xp_uv.c`, and XPC files.

## Integration Points

XPC calls `xpc_set_interface()` and `xpc_clear_interface()` as it loads/unloads. XP clients consume the exported registration and messaging API. UV-specific XP initialization fills the physical address, remote copy, CPU-to-NASID, and memory protection hooks used by XPC partition discovery and setup.

## Risks

`enum xp_retval` comments warn new values must be appended before `xpUnknownReason`, so reordering breaks ABI-like expectations across modules. `XPC_MAX_NCHANNELS` is capped by protocol layout assumptions. Callback functions may be invoked from contexts with restrictions, and notify callbacks must not block. The inline wrappers silently do nothing for `xpc_received()` if XPC is absent, which callers must account for during unload races.

## Test/Build Signals

Build signals include modules compiling against exported XP symbols and matching callback signatures. Runtime signals include successful `xpc_connect()` registration, `xpPayloadTooBig` for oversized payloads, `xpNotLoaded` before XPC registers its interface, and correct status propagation from send/receive/disconnect paths.
