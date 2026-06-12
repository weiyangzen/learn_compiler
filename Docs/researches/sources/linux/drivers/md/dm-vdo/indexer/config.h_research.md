# Research: sources/linux/drivers/md/dm-vdo/indexer/config.h

## Purpose
`config.h` declares runtime and on-disk UDS configuration formats plus APIs for creating, validating, writing, freeing, and logging configurations.

## Important APIs/Data Structures
- Constants define defaults for volume-index mean delta, cache chapters, sparse sample rate, and maximum zones.
- `struct uds_configuration` stores block device, size/offset, geometry, nonce, zone/read-thread counts, cache size, volume-index delta, and sparse sampling.
- `struct uds_configuration_8_02` and `struct uds_configuration_6_02` define packed persisted forms, with 8.02 adding remapped virtual/physical chapter fields.
- API declarations mirror `config.c`.

## Control Flow
The header establishes two flows: runtime construction from `uds_parameters`, and persistence validation/write through buffered IO. Callers treat the packed structs as disk format and the runtime `uds_configuration` as the active in-memory contract.

## Dependencies
It depends on `geometry.h`, `indexer.h`, and `io-factory.h` for geometry, user parameters/record concepts, block device declarations, and buffered IO types.

## Integration Points
Configuration is consumed by geometry, volume-index, chapter-index, request scheduling, and storage IO setup. The packed forms are read and written by the config implementation and must match persisted metadata expectations.

## Risks
- Packed struct layout is persistent ABI; changing fields or order breaks compatibility.
- Runtime fields such as `bdev`, `offset`, and `size` are not in the packed configuration and must come from current parameters.
- `MAX_ZONES` also constrains delta-index load arrays, so changes must be coordinated with `delta-index.h`.

## Test/Build Signals
Build signals include all packed structs compiling with expected sizes and all users honoring `__must_check` APIs. Tests should compare encoded bytes for both on-disk versions and validate runtime-only field handling.
