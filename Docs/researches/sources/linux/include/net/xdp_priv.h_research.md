# Research: sources/linux/include/net/xdp_priv.h

## Purpose
This private header exposes the XDP memory allocator record used by `net/core/xdp.c` and tracepoints. It is intentionally narrow and not a public driver API.

## Important APIs/Data Structures
- `struct xdp_mem_allocator` contains an `xdp_mem_info`, either a generic allocator pointer or `struct page_pool *`, an rhashtable node, and an RCU head.

## Control Flow
XDP memory-model registration code allocates and inserts these records into a hash table keyed by memory id/type. Lookup users can identify the allocator/page pool for return paths, and unregister paths remove entries and defer freeing through RCU.

## Dependencies
The header depends on `linux/rhashtable.h`, `net/xdp.h`, RCU lifetime, and page-pool/generic allocator semantics. It is private to core XDP code but also included by XDP trace event definitions.

## Integration Points
It integrates XDP memory registration, packet return, page-pool accounting, and tracepoints that need allocator visibility.

## Risks
Because it exposes private layout to trace code, layout changes must update all users together. Hash table and RCU misuse can lead to stale allocator pointers in packet return paths. The union requires callers to know the memory type before interpreting the pointer.

## Test/Build Signals
Build signal is successful compilation of `net/core/xdp.c` and XDP trace events. Runtime signals include memory-model register/unregister stress, tracepoint enablement, and packet return after allocator removal.
