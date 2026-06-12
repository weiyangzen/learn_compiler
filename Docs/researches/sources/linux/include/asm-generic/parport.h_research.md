# Research: sources/linux/include/asm-generic/parport.h

## Purpose
Provides generic parallel-port PC-style I/O constants and callbacks.

## Important APIs/Data Structures
- Inline functions: `parport_pc_find_nonpci_ports`.

## Control Flow
Callers enter through the inline helpers (`parport_pc_find_nonpci_ports()`); those helpers usually reduce to arithmetic on arguments, architecture hook calls, or fallback macros at compile time. Configuration branches visible here include `CONFIG_ISA`.

## Dependencies
- Includes: None visible in this header.
- Configuration symbols: `CONFIG_ISA`.

## Integration Points
It is an asm-generic fallback header consumed by architecture headers that either include it directly or override selected symbols before inclusion. Integration is mainly through inline APIs compiled into call sites. Consumers depend on the exact symbol names and on whether architecture headers define overrides before this file is included.

## Risks
- Memory ordering and concurrency semantics are part of the ABI; replacing an atomic, barrier, or interrupt-state operation with a plain access can introduce races that tests may only expose under SMP or preemption stress.
- I/O accessor changes can break device drivers through wrong ordering, address-space translation, endian conversion, or resource lifetime assumptions.

## Test/Build Signals
- Primary validation is compile coverage under architectures that include this asm-generic header, with both default fallback and architecture-override configurations where applicable.
- Build matrices should toggle visible configuration branches such as `CONFIG_ISA`.
