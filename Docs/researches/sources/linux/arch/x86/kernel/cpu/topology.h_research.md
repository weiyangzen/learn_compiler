# Research: sources/linux/arch/x86/kernel/cpu/topology.h

## Purpose
This header declares the x86 topology parsing/fixup interfaces and provides inline helpers for manipulating APIC IDs relative to topology domains.

## Important APIs/data structures
- `struct topo_scan`: transient parser state carrying domain shifts/counts, legacy EBX CPU count data, and AMD-specific node metadata.
- Function declarations for topology parsing:
  - `cpu_init_topology()`
  - `cpu_parse_topology()`
  - `cpu_parse_topology_ext()`
  - `cpu_parse_topology_amd()`
  - `cpu_topology_fixup_amd()`
- Inline helpers:
  - `topo_shift_apicid()`
  - `topo_relative_domain_id()`
  - `topo_domain_mask()`
  - `topology_update_dom()`
  - `topology_unit_count()` stub for !APIC builds

## Control flow
There is no direct runtime flow beyond the inline helpers. The header encodes how domain shift data in `x86_topo_system` and `topo_scan` should be interpreted by parsers and callers.

## Dependencies
- Global topology-domain enum and `x86_topo_system`.
- Optional local-APIC support to expose `topology_unit_count()`.

## Integration points
- Shared by topology parsers and AMD-specific fixup code.
- Inline helpers are used by topology and CPU-info paths to normalize APIC IDs across domain levels.

## Risks
- The helpers assume domain shifts and sizes are initialized consistently; bad parser state propagates widely.
- `struct topo_scan` is a compact but central contract between multiple parser implementations.

## Test/build signals
- Compile-time signal is strong because many topology sources include this header.
- Runtime validation is indirect through correct CPU domain IDs and counts.
