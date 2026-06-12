# Research: sources/linux/block/partitions/sysv68.c

## Purpose
Parses Motorola System V/68 slice tables. It validates a `MOTOROLA` volume identifier, locates the slice table via the config block, and creates partitions for individual slices.

## Important APIs/Data Structures
- `sysv68_partition(struct parsed_partitions *state)`: only entrypoint.
- Local metadata structs: `volumeid`, `dkconfig`, `dkblk0`, `slice`.
- Uses `ios_slcblk` and `ios_slccnt` from the config block to locate the slice table.

## Control Flow
The parser reads sector 0, checks the eight-byte `MOTOROLA` signature, and extracts the slice-table block number and entry count. It then reads the slice table sector, subtracts one from the slice count because the last slice represents the whole disk, and iterates remaining entries until `state->limit` is hit. Each non-zero slice becomes a Linux partition, and the output buffer is annotated with `sysV68: ... (sN)` tags.

## Dependencies
- `check.h` for reads, partition publication, and buffer output.
- Big-endian conversion helpers.

## Integration Points
- Connects a niche Motorola disk format to the generic partition framework.
- Adds human-readable slice numbering to the partition print buffer.

## Risks
- The implementation assumes the slice table resides wholly within one sector read at `ios_slcblk`.
- It trusts the disk-provided slice count except for dropping the final whole-disk entry.
- No explicit range validation is performed against device capacity.

## Test/Build Signals
- Small standalone parser with no config variability.
- Tests should cover valid signatures, missing `MOTOROLA` headers, and slice tables with zero-sized or whole-disk-only entries.
