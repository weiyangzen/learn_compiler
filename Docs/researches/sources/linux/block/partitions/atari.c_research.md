# Research: sources/linux/block/partitions/atari.c

## Purpose
This file implements Atari AHDI and ICD/Supra partition parsing. It recognizes Atari root sectors, publishes primary partitions, follows linked extended partitions, and optionally reads the extra ICD partition table entries.

## Important APIs/Data Structures
- `VALID_PARTITION` is the main heuristic for deciding whether a root sector looks Atari-formatted at all.
- `OK_id()` restricts accepted partition IDs for ICD entries to known types such as `GEM`, `BGM`, `LNX`, `SWP`, and `RAW`.
- `atari_partition()` is the exported probe.
- Layout structs come from `atari.h`, especially `struct rootsector` and `struct partition_info`.

## Control Flow
- The parser bails out early unless the queue logical block size is exactly 512, because Atari metadata is expressed in 512-byte LBAs.
- It reads sector 0, checks whether at least one primary entry passes the Atari heuristic, and returns 0 if not.
- Primary entries with non-`XGM` IDs are published directly.
- `XGM` entries are treated as extended partitions: the parser follows the linked subtable chain, publishing the first subpartition from each node and following the second entry as the next `XGM` link.
- If no AHDI extended partition was found, the code optionally scans the `icdpart[]` extension entries for additional ICD/Supra partitions.

## Dependencies
- Uses `check.h` for generic partition publication and `atari.h` for packed on-disk layout definitions.
- Depends on `<linux/ctype.h>` and endian helpers for validation.

## Integration Points
- Included by `core.c` when `CONFIG_ATARI_PARTITION` is enabled.
- Publishes Linux-visible partitions that may represent Atari native, Linux, swap, or raw regions depending on the embedded IDs.

## Risks
- There is no strong magic signature for Atari tables, so detection is heuristic and based on plausible entry fields.
- Extended-partition traversal trusts on-disk chaining and can emit warnings or stop early on malformed links.
- The 512-byte-sector assumption is strict; devices with different logical block sizes are intentionally ignored.

## Test/Build Signals
- Useful tests include plain AHDI tables, extended `XGM` chains, ICD extension tables, and malformed root sectors that should not be misdetected.
- Build requirements are light because most complexity is encoded in local structures and probe logic.
