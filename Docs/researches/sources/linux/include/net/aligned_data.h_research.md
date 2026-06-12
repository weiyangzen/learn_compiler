# Research: sources/linux/include/net/aligned_data.h

## Purpose

This header centralizes network-wide counters that need cacheline alignment on SMP builds. Its goal is to reduce false sharing for hot global accounting fields.

## Important APIs/Data Structures

`struct net_aligned_data` contains `net_cookie`, and under `CONFIG_INET`, TCP and UDP memory allocation counters. Each field is annotated with `____cacheline_aligned_in_smp`, making the structure a shared storage area for hot atomics that should not share cachelines under SMP.

## Control Flow

There is no local control flow. Other networking code updates the exported `net_aligned_data` instance through atomic operations. The header only defines layout and exposes the global object.

## Dependencies

It depends on `linux/atomic.h` for `atomic64_t` and `atomic_long_t`, and `linux/types.h` for common kernel types. The `CONFIG_INET` guard ties TCP/UDP memory counters to the IPv4/IPv6 networking configuration.

## Integration Points

Network core code uses `net_aligned_data.net_cookie` for global cookie/accounting state. INET protocol code uses the TCP and UDP memory allocation atomics when enabled. The exported object becomes part of global networking state and must be defined by a corresponding C file.

## Risks

The main risk is accidental layout regression: adding fields without cacheline alignment can reintroduce false sharing. Since this is global mutable state, all users must use atomic access patterns. Configuration-dependent fields mean code using TCP/UDP counters must be guarded consistently with `CONFIG_INET`.

## Test/Build Signals

Build signals include allmodconfig-style builds with and without `CONFIG_INET`, plus SMP and non-SMP configurations. Performance and correctness signals include stable TCP/UDP memory accounting under load and no undefined symbol for `net_aligned_data`.
