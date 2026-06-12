# Research: sources/linux/include/trace/events/net_probe_common.h

## Purpose
Provides common trace-entry field and assignment macros for network probe headers that need socket family, port, and IPv4/IPv6 address capture without duplicating logic.

## Important APIs/Data Structures
This file does not define standalone trace events. It provides macro fragments for address fields, address assignment, and address printing, including IPv6-aware variants guarded by `IS_ENABLED(CONFIG_IPV6)`.

## Control Flow
Including trace headers expand these macros inside `TP_STRUCT__entry`, `TP_fast_assign`, and `TP_printk`. At trace time, callers copy socket address state into fixed trace buffers and print either IPv4 or IPv6 fields according to the socket family.

## Dependencies
It relies on including files to provide networking types such as `struct sock`, `struct inet_sock`, address arrays, and protocol family values. IPv6 sections are compiled only when IPv6 support is enabled.

## Integration Points
Used by network-related trace headers, including the listed MPTCP header, to keep socket identity fields consistent across trace systems. It is part of the trace include surface rather than a direct runtime module.

## Risks
Because it is macro-only, field names and local variables must match the expectations of the including trace event. Address copying must handle IPv4-mapped and IPv6 sockets correctly. Changes here can affect every tracepoint that expands these macros.

## Test/Build Signals
Build signals come from successful compilation of all including trace headers in both IPv4-only and IPv6 configurations. Runtime signals are correctly formatted socket addresses in events that use the common macros.
