# Research: sources/gcc/libgomp/plugin/build-target-indirect-htab.h

## Purpose
This header implements host-side construction of an indirect-function address map intended to be copied to a target device. In the GCN plugin it supports newer indirect-clause binaries by materializing a hash table that maps host function addresses to device addresses.

## Important APIs/Data Structures
- Key type and address packing:
  - `typedef unsigned __int128 hash_entry_type`
  - `INDIRECT_HOST_ADDR`
  - `INDIRECT_DEV_ADDR`
  - `SET_INDIRECT_ADDRS`
- Local hash hooks required by `hashtab.h`:
  - `htab_alloc`
  - `htab_free`
  - `htab_hash`
  - `htab_eq`
- Main entrypoint:
  - `create_target_indirect_map`
- External/embedded data structure:
  - `htab_t` / `struct htab` from `hashtab.h`

## Control Flow
1. The header defines a packed 128-bit entry format carrying both host and device addresses.
2. `create_target_indirect_map` creates a hash table sized for the number of indirect functions.
3. For each `(host_addr, device_addr)` pair, it packs the pair into `hash_entry_type`, finds an insertion slot with `htab_find_slot`, and stores the value.
4. It computes the serialized size of the resulting table as `sizeof(struct htab)` plus one array element per hash slot.
5. The raw hash-table pointer is returned to the caller so it can be copied into device memory verbatim.

## Dependencies
- Standard allocation interfaces:
  - `malloc`
  - `free`
- Integer and pointer-width assumptions:
  - `uintptr_t`
  - `uint64_t`
  - `unsigned __int128`
- GCC hash-table implementation from `hashtab.h`, which this header tailors by defining the expected helper symbols/macros first.

## Integration Points
- `plugin-gcn.c` includes this header under `USE_HASHTAB_LOOKUP_FOR_INDIRECT` and uses `create_target_indirect_map` during image loading.
- The generated table is copied to target memory and its address is written into `GOMP_INDIRECT_ADDR_HMAP` on the device side.
- The design assumes host-side initialization is valid only when pointer-size/layout expectations match device-side consumption.

## Risks
- `htab_eq` compares `INDIRECT_HOST_ADDR (x)` with itself rather than with `INDIRECT_HOST_ADDR (y)`, which makes equality always true for any probe with the same function call path; if intentional, it is non-obvious, and if accidental, it would corrupt lookup behavior.
- The comments explicitly note host/device pointer-size and endianness assumptions; portability is narrow.
- The function returns a raw hash-table allocation with no local ownership abstraction, so lifecycle management depends entirely on the caller.
- Loop index `i` is `int` while `count` is `size_t`; very large counts could overflow the loop variable.

## Test/Build Signals
- The `_Static_assert` on entry size is the strongest immediate build-time guard.
- This header is only meaningful when included into a plugin translation unit that already provides the right environment and device-side consumer.
- Functional validation is likely indirect: image-loading tests for OpenMP `declare target indirect` or reverse-indirect dispatch on GCN would exercise it.
