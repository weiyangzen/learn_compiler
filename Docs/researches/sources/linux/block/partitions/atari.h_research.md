# Research: sources/linux/block/partitions/atari.h

## Purpose
This header defines the packed on-disk structures used by the Atari partition parser. It exists so `atari.c` can interpret the root sector and partition entries exactly as they appear on disk.

## Important APIs/Data Structures
- `struct partition_info` stores one Atari partition entry: flags, a three-character ID, start sector, and size.
- `struct rootsector` models the complete Atari root sector, including boot-code padding, four primary partitions, eight ICD extension partitions, bad-sector-list metadata, and checksum fields.
- `__packed` on `struct rootsector` is essential because the layout must match the raw disk sector byte-for-byte.

## Control Flow
- The header has no runtime control flow. Its role is to provide field offsets and widths used by `atari_partition()` when validating and walking the table.

## Dependencies
- Includes `<linux/compiler.h>` for `__packed`.
- Uses fixed-width integer types expected to be available through surrounding includes in the compilation unit.

## Integration Points
- Consumed directly by `sources/linux/block/partitions/atari.c`.
- The structure definitions act as part of the parser's compatibility contract with Atari-formatted media.

## Risks
- Any accidental layout change would break parsing silently because the compiler would still accept the code while field offsets shifted.
- The file contains legacy format knowledge that is easy to misunderstand without the corresponding parser logic.

## Test/Build Signals
- Build success mostly confirms the declarations remain syntactically valid.
- Runtime confidence comes from `atari.c` successfully parsing known-good Atari root sectors using these exact layouts.
