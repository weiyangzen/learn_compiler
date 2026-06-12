# Research: sources/linux/drivers/md/dm-vdo/physical-zone.h

## Purpose
`physical-zone.h` defines the physical-zone and PBN-lock interface used by VDO allocation, dedupe, compression, and block-map update paths.

## Important APIs and Data Structures
- `enum pbn_lock_type` distinguishes read locks, data write locks, and block-map write locks.
- `struct pbn_lock` stores implementation pointer, holder count, compressed fragment lock count, provisional-reference flag, increment limit, and atomic increment claims.
- `struct physical_zone` stores zone/thread identity, `pbn_operations` map, lock pool pointer, block allocator, and next-zone pointer.
- `struct physical_zones` owns a flexible array of physical zones.
- Declared APIs cover lock inspection/downgrade/claiming, provisional references, zone lifecycle, lock lookup/acquire/release, block allocation, and dump.

## Control Flow
- Callers create all physical zones for a VDO, then use zone-specific lock and allocation functions on the responsible physical-zone thread.
- PBN locks protect physical block reference/ownership transitions until released through `vdo_release_physical_zone_pbn_lock()`.
- Allocation may synchronously succeed or asynchronously continue elsewhere depending on allocator state.

## Dependencies
- Includes Linux atomics and VDO `types.h`.
- Relies on implementation-side definitions of lock pools and block allocators.

## Integration Points
- Used by data VIO write flow, compressed packer lock sharing, dedupe advice validation, block map updates, and logical-zone allocation selection.
- The inline `vdo_pbn_lock_has_provisional_reference()` supports callers checking pending allocator reference ownership.

## Risks
- The struct layout exposes mutable lock fields; incorrect direct updates can break holder counts or reference accounting.
- `fragment_locks` and increment counters are small fields; overflow assumptions rely on maximum VIO limits and prompt release.

## Test/Build Signals
- Compile tests should verify all lock type enum values have matching implementation entries.
- Behavioral tests should exercise lock lifecycle and allocation paths across multiple physical zones.
