# Research: sources/gcc/libgomp/config/accel/target-indirect.c

## Purpose
This file implements host-to-target indirect function pointer mapping for accelerator targets, with a hash-table fast path and a linear-search fallback.

## Important APIs/Data Structures
Important globals are `GOMP_INDIRECT_ADDR_MAP` and `GOMP_INDIRECT_ADDR_HMAP`. The main APIs are `build_indirect_map` and `GOMP_target_map_indirect_ptr`, and the hash representation packs host and device addresses into an `unsigned __int128`.

## Control Flow
On first use, `build_indirect_map` counts the NULL-terminated address-pair table, allocates a hashtable, and inserts each host/device pair. Lookup returns `NULL` unchanged, otherwise probes the hash map and falls back to returning the original pointer if no mapped device address exists.

## Dependencies
It depends on `libgomp.h`, `hashtab.h`, `gomp_malloc`, and the runtime-populated `GOMP_INDIRECT_ADDR_MAP`. The fast path assumes host and device agree on the packed entry layout.

## Integration Points
Target startup code, such as the GCN kernel entry path, may call `build_indirect_map` to support older hosts. Compiler-generated indirect calls rely on `GOMP_target_map_indirect_ptr` to resolve device-callable targets.

## Risks
Packing addresses into `unsigned __int128` bakes in pointer-size assumptions and some endianness expectations. A stale or malformed mapping table would silently return the host pointer instead of a device one.

## Test/Build Signals
Signals include successful hash-map construction from plugin-provided address tables, correct mapping of non-NULL indirect pointers, and preserved behavior for older hosts that do not prebuild the hash.
