# Research: sources/linux/include/net/netevent.h

## Purpose
This header defines the networking event notifier interface for cross-subsystem notifications.

## Important APIs and Data Structures
`struct netevent_redirect` carries old/new destination entries plus the neighbour for redirect events. `enum netevent_notif_type` defines neighbour update, redirect, delay probe, and IPv4/IPv6 multipath hash update events. APIs register, unregister, and call netevent notifier chains.

## Control Flow
Subsystems register a notifier block, networking code calls `call_netevent_notifiers()` with an event ID and payload, and listeners react to neighbour or routing changes.

## Dependencies
It depends on notifier blocks and forward declarations for destination and neighbour objects.

## Integration Points
It integrates neighbour cache, routing, multipath, and consumers that need asynchronous network state change notifications.

## Risks
Payload type must match the event ID; notifier callbacks must not assume stronger locking than the caller provides.

## Test and Build Signals
Build signal is notifier users compiling. Runtime signals include callbacks firing for neighbour updates, redirects, delay probes, and multipath hash changes.
