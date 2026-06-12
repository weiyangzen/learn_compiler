# Research: sources/linux/drivers/md/dm-vdo/indexer/hash-utils.h

## Purpose
`hash-utils.h` provides inline helpers for extracting fixed byte ranges from a UDS record name and mapping those bytes to volume-index, chapter-index, sampling, delta-list, address, and hash-slot values.

## Important APIs/Data Structures
- Byte-range constants divide the record name into volume-index bytes, chapter-index bytes, and sampling bytes.
- `uds_extract_chapter_index_bytes()` returns a 48-bit chapter hash value from bytes 8 through 13.
- `uds_extract_volume_index_bytes()` returns a 64-bit volume hash value from bytes 0 through 7.
- `uds_extract_sampling_bytes()` returns a 16-bit sampling value from bytes 14 and 15.
- `uds_hash_to_chapter_delta_list()` and `uds_hash_to_chapter_delta_address()` use geometry bit fields to select the delta list and address.
- `uds_name_to_hash_slot()` maps chapter-index bytes modulo a caller-supplied slot count.

## Control Flow
All operations are inline extraction/transformation helpers. Callers pass a record name and, when needed, geometry; the helper reads big-endian byte ranges and applies masks/shifts/modulo to produce deterministic index locations.

## Dependencies
It includes local numeric helpers for unaligned big-endian reads, `geometry.h` for chapter address/list bit counts, and `indexer.h` for `struct uds_record_name`.

## Integration Points
`chapter-index.c` uses these helpers to choose the delta list and address for record insertion/search. Other indexer components can use the volume and sampling extraction helpers for volume-index placement and sparse sampling decisions.

## Risks
- Byte offsets are part of the hash partitioning contract; changing them breaks lookup compatibility.
- `uds_hash_to_chapter_delta_list()` assumes `chapter_delta_list_bits` fits the shift/mask expression.
- `uds_name_to_hash_slot()` does not guard against `slot_count == 0`; callers must validate.

## Test/Build Signals
Tests should use fixed record-name byte arrays to verify extraction, list/address masking for multiple geometries, and modulo slot behavior. Build signals include unaligned-access helper availability through `numeric.h`.
