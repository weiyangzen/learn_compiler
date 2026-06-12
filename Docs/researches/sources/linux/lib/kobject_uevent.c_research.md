# Research: sources/linux/lib/kobject_uevent.c

## Purpose
This file implements kobject userspace event delivery. It formats uevent environment variables, handles synthetic events, broadcasts over netlink, optionally invokes a usermode helper, and manages per-network-namespace uevent sockets.

## Important APIs and Data Structures
- `kobject_synth_uevent()` parses synthetic action strings and optional UUID/argument payloads.
- `kobject_uevent_env()` builds and sends a uevent with optional caller environment.
- `kobject_uevent()` is the simple wrapper without extra environment.
- `add_uevent_var()` appends formatted key-value strings to `struct kobj_uevent_env`.
- `uevent_seqnum` provides global sequence numbers.
- `struct uevent_sock` tracks netlink sockets in `uevent_sock_list` when networking is enabled.

## Control Flow
Synthetic event parsing first identifies an action, then optionally parses a UUID followed by alphanumeric `KEY=VALUE` arguments into `SYNTH_*` environment variables. Normal event sending locates the top kset, applies suppression and kset filters, resolves a subsystem name, allocates an environment, adds `ACTION`, `DEVPATH`, `SUBSYSTEM`, caller-provided variables, kset-provided variables, action-specific state, and `SEQNUM`, then broadcasts over netlink. If `CONFIG_UEVENT_HELPER` is enabled, it may append `HOME` and `PATH`, build argv, and invoke the configured helper asynchronously.

## Dependencies
The file depends on kobjects, ksets, netlink sockets, network namespaces, user namespaces, UUID validation, ctype helpers, slab allocation, kmod usermode helper APIs, and sysctl support for the legacy helper path.

## Integration Points
`kobject.c` calls into this file for move, add, and automatic remove notifications. Ksets provide optional `filter`, `name`, and `uevent` callbacks. Userspace receives events through `NETLINK_KOBJECT_UEVENT`; privileged userspace can also send netlink uevents into a target namespace subject to `CAP_SYS_ADMIN`.

## Risks
Environment buffers have fixed size and key-count limits; `add_uevent_var()` returns `-ENOMEM` and warns on overflow. Synthetic argument parsing is intentionally restrictive and rejects malformed keys or values. Namespace tagging decides whether events are untagged or targeted, so incorrect namespace callbacks can leak or suppress notifications. ENOBUFS/ESRCH are treated as userspace-handled and not fatal.

## Test/Build Signals
Build behavior depends on `CONFIG_NET` and `CONFIG_UEVENT_HELPER`. Init hooks are `postcore_initcall()` for pernet uevent sockets and helper sysctl. Runtime signals include sequence number increments, warnings on malformed synthetic events, netlink broadcast return codes, and userspace-visible uevent streams.
