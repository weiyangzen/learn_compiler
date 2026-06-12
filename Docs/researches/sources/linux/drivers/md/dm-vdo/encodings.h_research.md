# Research: sources/linux/drivers/md/dm-vdo/encodings.h

## Purpose
`encodings.h` is the central declaration point for VDO on-disk and packed in-memory formats. It defines versioned headers, volume geometry, block map entries/pages, recovery journal encodings, slab journal/reference-count structures, layout/configuration records, superblock component state, and small inline pack/unpack helpers that make those formats endian-stable.

## Important APIs/Data Structures
- `struct version_number`, `struct packed_version_number`, `struct header`, and `struct packed_header` provide versioned component metadata.
- `struct volume_geometry`, `struct volume_region`, and `struct index_config` describe the device layout and index/data regions.
- `struct block_map_entry`, `struct block_map_page_header`, `struct block_map_page`, and `enum block_map_page_validity` define compact logical-to-physical mapping storage.
- Recovery journal declarations include `struct recovery_journal_entry`, packed journal-entry variants, `struct recovery_block_header`, `struct packed_journal_header`, and `struct packed_journal_sector`.
- Slab persistence structures include `struct packed_reference_block`, `struct slab_depot_state_2_0`, `struct slab_journal_entry`, `struct packed_slab_journal_block_header`, `struct slab_summary_entry`, and helpers for packed journal/reference metadata.
- Layout and superblock declarations include `struct layout`, `struct partition`, `struct vdo_config`, `struct vdo_component`, `struct vdo_component_states`, and component-state encode/decode prototypes.

## Control Flow
This header has no standalone runtime loop, but it shapes control flow through inline conversion routines. Callers pack mutable kernel structs before writing disk blocks, unpack disk records before validation/use, compute derived sizes such as block-map page counts and reference-count storage, advance/compare journal points, and delegate heavier parsing/validation to declared functions such as `vdo_parse_geometry_block()`, `vdo_validate_block_map_page()`, `vdo_initialize_layout()`, and `vdo_decode_super_block()`.

## Dependencies
The file depends on Linux block, CRC, limits, and UUID types plus local `numeric.h`, `constants.h`, and `types.h`. It assumes fixed-width VDO typedefs such as physical block numbers, logical block numbers, nonces, sequence numbers, page numbers, slab counts, and mapping-state enums.

## Integration Points
This header is consumed by VDO metadata code that reads/writes the superblock, layout, block map, recovery journal, slab depot, and slab journal. It also bridges the VDO target to the UDS index configuration through `struct index_config` and `struct volume_geometry`. The CRC helper `vdo_crc32()` is a shared checksum utility for encoded metadata.

## Risks
- Packed bitfields in `struct block_map_entry` explicitly depend on byte order; unsupported compiler/architecture behavior would corrupt mapping state or high PBN bits.
- Many structs are disk ABI. Field order, packing, and endian conversions must remain stable across upgrades.
- Size computations around block counts, slab counts, and page counts can overflow if callers bypass validation.
- Recovery journal and slab journal packed forms have multiple historical variants; using the wrong version risks replay failure or silent metadata misinterpretation.

## Test/Build Signals
Useful signals are compile-time coverage of packed structs and inline helpers, metadata encode/decode tests that round-trip across endian formats, block-map page validation against nonce/PBN mismatches, journal point ordering tests, and superblock/layout decode tests for supported versions. `__must_check` annotations on several declared APIs indicate callers are expected to propagate validation failures.
