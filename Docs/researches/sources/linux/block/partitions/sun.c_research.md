# Research: sources/linux/block/partitions/sun.c

## Purpose
Parses Sun disklabels and optional Sun VTOC metadata, exposing up to eight partitions and attaching RAID or whole-disk flags when the validated VTOC supplies those IDs.

## Important APIs/Data Structures
- `sun_partition(struct parsed_partitions *state)`: scanner entrypoint.
- Local `struct sun_disklabel`, nested `sun_vtoc`, `sun_info`, and `sun_partition`.
- Signatures/constants: `SUN_LABEL_MAGIC`, `SUN_VTOC_SANITY`, `SUN_WHOLE_DISK`, `LINUX_RAID_PARTITION`.
- XOR checksum verification across the entire label.

## Control Flow
The function reads sector 0, validates the Sun magic, and XOR-checks all 16-bit words in the label. It then decides whether a VTOC is usable by checking sanity/version/nparts, while also preserving compatibility with older Linux-Sun labels that have zeroed VTOC metadata. The parser computes sectors-per-cylinder from geometry fields, iterates each partition, and for non-zero entries publishes a partition at `start_cylinder * spc`. If the VTOC is valid or compatible, it inspects each VTOC ID to mark Linux RAID or whole-disk entries.

## Dependencies
- `check.h` partition helpers.
- Big-endian conversions and kernel logging.

## Integration Points
- Populates standard partition entries and uses `flags` for RAID and whole-disk semantics.
- Uses the same `parsed_partitions` output buffer as other scanners.

## Risks
- Geometry fields (`ntrks`, `nsect`) directly influence start-sector calculations; corrupted geometry can yield bad offsets even with a good outer magic.
- The compatibility fallback intentionally treats all-zero VTOC fields as acceptable, which preserves legacy behavior but weakens strict validation.
- Checksum failure rejects the whole label.

## Test/Build Signals
- No complex build-time branching.
- Useful test cases include valid labels with/without VTOC, RAID and whole-disk IDs, and checksum corruption.
