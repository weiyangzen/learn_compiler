# Research: sources/linux/drivers/md/dm-vdo/message-stats.c

## Purpose
`message-stats.c` serializes VDO configuration and runtime statistics into a textual, object-like status format for device-mapper messages or management interfaces.

## Important APIs and Data Structures
- Public APIs are `vdo_write_stats()` and `vdo_write_config()`.
- Helper writers append scalar fields (`u64`, `u32`, `u8`, `bool`, `block_count_t`, strings) to a caller-provided buffer and decrement remaining length.
- Structured writers serialize nested statistics for block allocator, commits, recovery journal, packer, slab journal, slab summary, ref counts, block map, hash locks, errors, bios, memory usage, UDS index, and top-level VDO statistics.
- `write_index_memory()` converts special UDS memory configuration constants into fractional values.

## Control Flow
- `vdo_write_stats()` allocates a temporary `struct vdo_statistics`, fetches live stats with `vdo_fetch_statistics()`, serializes them into the buffer, frees the temporary structure, and returns status.
- `write_vdo_statistics()` emits top-level fields first, then nested groups in a fixed order.
- `vdo_write_config()` serializes static physical/logical sizing, slab size, version, and index configuration from `vdo->states.vdo.config` and `vdo->geometry.index_config`.
- All writes use `scnprintf()`, relying on pointer/maxlen adjustment after each append.

## Dependencies
- Depends on VDO statistics definitions, dedupe/indexer configuration constants, thread-device, memory allocation, logger, and `vdo_fetch_statistics()`.
- Uses `types.h` for block count and VDO forward declarations.

## Integration Points
- Provides the formatted output consumed by VDO status/config message paths.
- Pulls packer, memory, index, block map, journal, allocator, bio, and error counters into a single serialized view.

## Risks
- The output is hand-built and not strict JSON: field names are unquoted and separator placement is manual. Consumers must match the existing format.
- `scnprintf()` truncation is not treated as an error; callers must provide sufficient buffer space if complete output is required.
- The helper functions take mutable `char **buf` and `unsigned int *maxlen`; incorrect caller state can underflow remaining length after truncation.

## Test/Build Signals
- Build requires all statistics structs to retain the referenced field names.
- Tests should cover full stats output with large enough buffer, truncation behavior, config output for special index memory sizes, and allocation failure in `vdo_write_stats()`.
