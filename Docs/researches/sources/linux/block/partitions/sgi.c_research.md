# Research: sources/linux/block/partitions/sgi.c

## Purpose
Parses SGI disklabels and translates up to sixteen SGI partitions into Linux block partitions, including RAID-flag propagation for SGI partitions marked as Linux RAID.

## Important APIs/Data Structures
- `sgi_partition(struct parsed_partitions *state)`: top-level scanner.
- Local `struct sgi_disklabel`, `struct sgi_partition`, and `struct sgi_volume`.
- `SGI_LABEL_MAGIC` and `LINUX_RAID_PARTITION`.
- Checksum calculation over the entire label.

## Control Flow
The scanner reads sector 0 and validates the SGI magic. It then computes the label checksum by summing all 32-bit big-endian words in the structure; any non-zero result is treated as corruption. If valid, it walks all sixteen partition entries, converting each `num_blocks` and `first_block` to published Linux partitions. Entries with SGI type `0xfd` are tagged with `ADDPART_FLAG_RAID`.

## Dependencies
- `check.h` and generic kernel endian helpers.
- Kernel logging for checksum-corruption warnings.

## Integration Points
- Emits SGI-discovered ranges into the shared partition framework.
- Adds RAID flags recognized by the rest of the block stack.

## Risks
- Linux block minors historically expose fewer partitions than SGI labels can describe; the comment notes this relies on some entries being zero-sized.
- There is no per-entry bounds checking beyond whatever `put_partition()` and callers enforce.
- Any checksum mismatch causes the entire label to be ignored.

## Test/Build Signals
- Straightforward build with no config gates.
- Regression tests should include valid checksum cases, corrupted labels, and RAID-typed partitions.
