# Research: sources/linux/include/linux/ipmi.h

## Purpose
This header declares the upper-layer kernel IPMI message-user API. It lets kernel clients create IPMI users, send commands, receive asynchronous messages, register command handlers, control maintenance/event behavior, inspect SMI metadata, and issue panic-time requests.

## Important APIs and Data Structures
Important structures are opaque `struct ipmi_user`, `struct ipmi_recv_msg`, `struct ipmi_user_hndl`, `struct ipmi_smi_watcher`, and `struct ipmi_smi_info`. APIs include `ipmi_create_user()`, `ipmi_destroy_user()`, address/LUN setters and getters, `ipmi_request_settime()`, `ipmi_request_supply_msgs()`, `ipmi_poll_interface()`, command registration helpers, maintenance-mode controls, event controls, watcher registration, address validation helpers, `ipmi_get_smi_info()`, `ipmb_checksum()`, and `ipmi_panic_request_and_wait()`.

## Control Flow
A client creates an IPMI user with callback handlers, sends requests with a message ID and address, receives `ipmi_recv_msg` callbacks, and frees messages through `ipmi_free_recv_msg()` or the embedded `done` method. Command receivers register netfn/cmd/channel tuples. Panic users call the special synchronous panic path.

## Dependencies
The header depends on UAPI IPMI structures, lists, procfs declarations, ACPI handles, and the lower SMI information model.

## Integration Points
It sits between kernel IPMI clients such as watchdog, platform, and management drivers and the IPMI message handler/SMI layer.

## Risks
Callbacks may run with locks held, so most IPMI APIs are unsafe from receive or watchdog pretimeout callbacks. Supplied-message APIs exist for low-memory contexts and require exact lifetime handling.

## Test/Build Signals
Builds should include IPMI message handler clients. Runtime tests should cover user create/destroy, callback quiescence after destroy, command registration conflicts, retries, maintenance mode, event delivery, and panic-safe request paths.
