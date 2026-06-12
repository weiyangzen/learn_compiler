# Research: sources/linux/include/net/tls_toe.h

## Purpose
This header defines the interface for TLS TCP offload engine devices that participate in hashing, unhashing, bypass decisions, and registration with the kernel TLS TOE layer.

## Important APIs/Data Structures
- `TLS_TOE_DEVICE_NAME_MAX` bounds device names.
- `struct tls_toe_device` records the TOE device name, list linkage, reference count, module owner, and callback operations for hash, unhash, bypass, release, and get.
- `tls_toe_bypass()`, `tls_toe_hash()`, and `tls_toe_unhash()` are socket lifecycle hooks.
- `tls_toe_register_device()` and `tls_toe_unregister_device()` manage TOE providers.

## Control Flow
A TOE driver fills `struct tls_toe_device` and registers it. Socket paths call the exported hash/unhash/bypass helpers, which select an appropriate registered TOE device and delegate to callbacks. Device callbacks can acquire/release references so the provider remains valid while sockets are using it.

## Dependencies
The header depends on list management, module ownership, refcounting, socket forward declarations, and TLS TOE implementation code that maintains the global device registry.

## Integration Points
It sits between kTLS/socket lifecycle code and vendor TOE drivers. Hash/unhash hooks likely align with TCP established/listen table transitions, while bypass allows a TOE to opt a socket out of offloaded handling.

## Risks
Reference counting and module ownership are central; unregistering a device while sockets still reference it can cause use-after-free if callbacks are wrong. The fixed name size can truncate names if callers do not validate. Callback return values define policy but are not documented in this header, so provider/core agreement is required.

## Test/Build Signals
Build signal is successful compilation of TOE providers and TLS core. Runtime tests should register/unregister a provider, exercise socket hash/unhash, verify module refcounts, test bypass decisions, and handle provider removal with live sockets.
