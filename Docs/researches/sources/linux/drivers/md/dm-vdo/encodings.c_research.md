# Research: sources/linux/drivers/md/dm-vdo/encodings.c

## Purpose

`encodings.c` implements platform-independent on-disk encoding, decoding, validation, and initialization for VDO geometry blocks, super blocks, component states, layouts, slab configuration, slab journal entries, and block map pages. It is the compatibility boundary between in-memory VDO structures and persistent metadata.

## Important APIs and Data Structures

- Header constants define supported component formats: geometry block `5.0` and legacy `4.0`, block map `2.0`, recovery journal `7.0`, slab depot `2.0`, layout `3.0`, component data `41.0`, volume version `67.0`, and super block `12.0`.
- `struct geometry_block` is the packed geometry prefix containing magic, header, and checksum.
- Public encoding APIs include `vdo_encode_volume_geometry()`, `vdo_parse_geometry_block()`, `vdo_encode_super_block()`, `vdo_decode_super_block()`, `vdo_decode_component_states()`, `vdo_validate_component_states()`, and `vdo_initialize_component_states()`.
- Layout APIs include `vdo_initialize_layout()`, `vdo_uninitialize_layout()`, `vdo_get_partition()`, and `vdo_get_known_partition()`.
- Slab and depot APIs include `vdo_configure_slab()`, `vdo_configure_slab_depot()`, and `vdo_decode_slab_journal_entry()`.
- Block-map helpers include `vdo_format_block_map_page()`, `vdo_validate_block_map_page()`, and `vdo_compute_new_forest_pages()`.
- `vdo_initialize_volume_geometry()` computes index size via UDS and lays out index/data regions.

## Control Flow

Geometry encoding writes the magic string, a versioned header, compatibility fields, nonce, UUID, optional `bio_offset`, region entries, index config, and CRC. Parsing checks magic, validates the header for legacy or current geometry version, decodes fields, and verifies checksum.

Super-block decoding is split. `vdo_decode_super_block()` validates the fixed super-block header and checksum. `vdo_decode_component_states()` then starts at `VDO_COMPONENT_DATA_OFFSET`, decodes compatibility data, validates volume version, and calls `decode_components()` for VDO component data, layout, recovery journal state, slab depot state, and block map state.

Encoding component states mirrors decoding: compatibility field, volume version, VDO component, layout, recovery journal, slab depot, block map, and final checksum in `vdo_encode_super_block()`. The encoded super block is asserted to fit in the first sector to reduce torn-write exposure.

Layout initialization carves fixed partitions from the front and back: block map from the beginning, slab summary and recovery journal from the end, and slab depot from remaining front space. Decoding reconstructs a linked partition list and validates that the required partitions exist and cover the layout.

Slab configuration computes reference-count blocks, data blocks, journal thresholds, blocking threshold, and scrubbing threshold from slab size and slab journal size. Slab depot configuration computes full slab count, rejects runt-only or too-many-slab layouts, and records first/last blocks plus zone count.

Component-state initialization builds a new VDO state for formatting: VDO config and nonce, volume version, starting recovery journal state, layout, slab depot state, block-map roots, and `VDO_NEW` state.

## Dependencies

This file depends on packed little-endian helpers and structure definitions from VDO headers, CRC helpers, logger, memory allocation, assertions, constants, indexer size calculation, status codes, and Linux `log2`/power-of-two utilities. UDS is used only to compute index size for volume geometry initialization.

## Integration Points

- `dm-vdo-target.c` uses decoding and validation during load, and initialization/encoding when formatting or saving component state.
- Block-map code relies on formatted and validated block map pages and forest-growth calculations.
- Recovery journal and slab depot loaders consume decoded component state structures.
- Physical growth code uses layout APIs to create next layouts and find partition regions for copy operations.
- The index region geometry feeds dedupe index parameters in `dedupe.c`.

## Risks

- Version validation is strict for most components. Any metadata format change must update constants, packed structures, sizes, and compatibility handling together.
- `decode_vdo_component()` calls `validate_version(version, VDO_COMPONENT_DATA_41_0, ...)`; the local helper expects expected-version first, so this ordering is suspicious and should be checked carefully in build/test review.
- Layout decoding validates partition coverage by summing partition counts into `start`, but linked-list order is allocation order rather than on-disk order; malformed overlap/gap cases need focused tests.
- Super-block checksum verification skips component interpretation until after size checks; unexpected header sizes map to unsupported-version style failures.
- Geometry versions before or equal to 4 omit `bio_offset`; callers must tolerate zero offset for legacy metadata.
- Slab threshold arithmetic is compact and depends on constants such as `MAXIMUM_VDO_USER_VIOS`; changing journal entry density or user VIO count can affect blocking/scrubbing margins.
- All encodings assume exact packed sizes and little-endian conversions. Structure drift in headers can silently alter persistence unless assertions and tests catch it.

## Test/Build Signals

- Round-trip tests should cover current and legacy geometry, super-block component states, layouts with required partitions, slab depot state, recovery journal state, block map state, and VDO component data.
- Negative tests should cover bad magic, header ID/version/size mismatches, checksum mismatch, unsupported super-block size, nonce mismatch, missing/extra partitions, physical/logical size mismatches, invalid slab sizes, and too many slabs.
- Build assertions should catch block-map page header size drift, encoded component payload size drift, and super-block sector-fit violations.
- Integration tests should format a new volume, load it, suspend/save, resume, grow logical, grow physical, and confirm metadata remains decodable and validated.
