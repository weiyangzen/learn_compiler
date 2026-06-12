# Research: sources/linux/drivers/md/dm-vdo/packer.h

## Purpose
`packer.h` defines the compressed block on-disk layout, packer bin structures, packer state, default sizing, and public API for compressed fragment packing in VDO.

## Important APIs and Data Structures
- `DEFAULT_PACKER_BINS` sets the default number of in-memory partial compressed-block bins.
- `struct compressed_block_header` stores packed version and per-slot compressed fragment sizes in little-endian format.
- `VDO_COMPRESSED_BLOCK_DATA_SIZE` and `VDO_MAX_COMPRESSED_FRAGMENT_SIZE` define payload capacity and the largest fragment worth packing.
- `struct compressed_block` overlays header plus data payload.
- `struct packer_bin` holds a sorted-list node, slots used, free bytes, and flexible array of incoming data VIOs.
- `struct packer` holds thread ID, bin list, canceled bin, flush generation, admin state, and statistics.
- Public APIs cover fragment lookup, lifecycle, stats, packing, flushing, cancellation, generation increment, drain/resume, and dump.

## Control Flow
- Data VIOs enter via `vdo_attempt_packing()` and are assigned to a bin.
- Flush/drain operations force bins to write or release pending VIOs.
- Fragment reads use mapping state to choose a compressed slot and validate the compressed block header.

## Dependencies
- Includes Linux list support and VDO `admin-state`, constants, encodings, statistics, types, and wait queue headers.
- Relies on `struct data_vio` fields from broader VDO headers even though they are not included directly here.

## Integration Points
- Used by write-path compression code, metadata mapping states, statistics collection, and administrative suspend/resume.
- Compressed block layout must remain compatible with decoding in read paths and persisted storage.

## Risks
- Header structure is `__packed`; changing it changes on-disk layout and breaks `BUILD_BUG_ON` expectations in the implementation.
- Flexible-array bin allocation sizes must match slot capacity expectations.
- Direct exposure of `struct packer` means other code can couple to fields that should stay packer-thread-owned.

## Test/Build Signals
- Compile checks should catch compressed header size drift.
- Behavioral tests should validate maximum fragment size, slot mapping, and state transitions across flush/drain/resume.
