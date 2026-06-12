# Research: sources/linux/block/partitions/osf.c

## Purpose
Parses OSF/1 disklabels and publishes their partition entries to the Linux block layer.

## Important APIs/Data Structures
- `osf_partition(struct parsed_partitions *state)`: only scanner entrypoint.
- Local `struct disklabel` with embedded `struct d_partition`.
- Constants `DISKLABELMAGIC` and `MAX_OSF_PARTITIONS`.
- Generic sector-read and partition-publication helpers.

## Control Flow
The function reads sector 0, then interprets the disklabel starting 64 bytes into the sector. It validates both magic fields, checks that the declared partition count does not exceed `MAX_OSF_PARTITIONS`, and then iterates through the partition array until either the table ends or `state->limit` is reached. Each non-zero-size entry is published using its raw sector offset and size.

## Dependencies
- `check.h` for I/O and publication helpers.
- Little-endian conversion helpers from kernel types.
- No external subtype integration.

## Integration Points
- One of the alternative partition scanners in the Linux block partition framework.
- Uses the shared `parsed_partitions` limit and output buffer.

## Risks
- The parser assumes the OSF label always begins at offset 64 within sector 0.
- It does not validate per-partition bounds against device size, only the table header.
- Corrupt magic or oversized partition counts cause the parser to decline entirely.

## Test/Build Signals
- Simple build surface with no config-specific branches.
- Functional tests should cover valid dual-magic labels, oversized partition counts, and non-zero partition offsets/sizes.
