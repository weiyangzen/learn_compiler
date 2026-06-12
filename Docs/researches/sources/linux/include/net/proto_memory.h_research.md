# Research: sources/linux/include/net/proto_memory.h

## Purpose
Provides inline socket protocol memory-pressure helpers and per-CPU memory allocation accounting helpers.

## Important APIs/Data Structures
`sk_has_memory_pressure`, global and protocol memory pressure checks, per-proto allocated-memory accessors, `proto_memory_pcpu_drain`, and allocation/free accounting helpers.

Source inventory: 1 structs, 0 enums, 0 callback typedefs, 1 macros, and 10 function declarations or inline helpers. Representative structs: `proto`. Representative enums: none found in this header. Representative macros: `SK_MEMORY_PCPU_RESERVE`. Representative functions/helpers: `sk_has_memory_pressure`, `proto_memory_pressure`, `sk_under_global_memory_pressure`, `sk_under_memory_pressure`, `proto_memory_allocated`, `max`, `sk_memory_allocated`, `proto_memory_pcpu_drain`, `sk_memory_allocated_add`, `sk_memory_allocated_sub`.

## Control Flow
Socket memory paths test pressure flags or memcg state, charge or uncharge per-CPU protocol allocation counters, and drain counters into protocol global counters when thresholds are crossed.

## Dependencies
The header includes `<net/sock.h>`, `<net/hotdata.h>`. Its include guard is `_PROTO_MEMORY_H`. No major conditional compilation branch is visible in this header.

## Integration Points
Used by protocol implementations through `struct proto`, socket memory accounting, memcg socket pressure, and per-CPU reserve management.

## Risks
Accounting is performance-sensitive and uses per-CPU counters. Incorrect signs, missing drains, or bypassing memcg checks can hide memory pressure or over-throttle sockets.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/proto_memory.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.
