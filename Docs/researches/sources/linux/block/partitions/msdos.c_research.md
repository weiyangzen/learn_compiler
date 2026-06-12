# Research: sources/linux/block/partitions/msdos.c

## Purpose
Implements the main MS-DOS/MBR partition parser and several nested-subpartition handlers. It discovers primary and extended partitions, rejects GPT-protective MBRs for the EFI parser, and optionally drills into BSD, Solaris, UnixWare, Minix, and AIX-related formats.

## Important APIs/Data Structures
- `msdos_partition(struct parsed_partitions *state)`: top-level MBR scanner.
- Core helpers: `nr_sects()`, `start_sect()`, `is_extended_partition()`, `msdos_magic_present()`, `set_info()`.
- Extended-chain walker: `parse_extended()`.
- Nested subtype parsers: `parse_bsd()`, `parse_solaris_x86()`, `parse_unixware()`, `parse_minix()`, plus FreeBSD/NetBSD/OpenBSD wrappers.
- AIX detector: `aix_magic_present()`.
- Uses `struct msdos_partition`, `struct fat_boot_sector`, and several local VTOC/disklabel structures.

## Control Flow
`msdos_partition()` reads sector 0 and first gives AIX a chance because some AIX disks omit the DOS `0x55aa` signature. If the DOS signature is absent, the probe declines. If present, it validates that each boot indicator is `0` or `0x80`; otherwise it falls back to checking whether the sector is actually a FAT boot sector and may still claim it. It then ignores GPT-protective MBRs so the EFI parser can take over. In the primary pass, it iterates the four MBR entries: normal partitions are published directly with synthesized per-slot UUID strings from the disk signature, RAID flags are set for Linux RAID types, and DM/EZD markers are appended to the output buffer. Extended partitions are handled specially: a tiny placeholder partition is emitted to discourage accidental formatting, then `parse_extended()` follows the linked list of EBRs, publishing logical partitions while defending against malformed third/fourth entries and infinite loops. After a newline, a second pass delegates subtype-specific probing for BSD/Solaris/UnixWare/Minix partitions nested inside primary MBR entries.

## Dependencies
- `check.h` for raw reads, partition publication, and output buffering.
- `<linux/msdos_fs.h>` and `<linux/msdos_partition.h>` for core MBR/FAT definitions.
- `efi.h` for GPT-protective MBR detection.
- Optional nested parser support behind config guards such as `CONFIG_BSD_DISKLABEL`, `CONFIG_SOLARIS_X86_PARTITION`, `CONFIG_UNIXWARE_DISKLABEL`, `CONFIG_MINIX_SUBPARTITION`, and `CONFIG_AIX_PARTITION`.

## Integration Points
- This is the default partition parser for a large class of disks and often acts as the gateway to other sub-format parsers.
- Publishes metadata UUIDs based on the MBR disk signature.
- Explicitly cooperates with the EFI/GPT parser by stepping aside on PMBR disks.
- Emits nested subtype details into `state->pp_buf`.

## Risks
- Extended-partition traversal depends on linked-list integrity and uses a hard loop cap of 100 to avoid infinite recursion; heavily corrupted chains may truncate discovery.
- The FAT-boot-sector fallback intentionally treats some invalid-boot-indicator sectors as claimable FAT volumes, which is practical but heuristic.
- Subpartition parsing is config-dependent, so behavior differs across builds.
- Placeholder sizing for extended partitions uses logical-sector assumptions that are called out in comments as imperfect on larger sectors.

## Test/Build Signals
- Build surface is broad because many optional subparsers compile conditionally.
- Regression tests should cover plain MBR, logical partitions in EBR chains, protective GPT MBRs, FAT boot sectors without valid partition tables, and each enabled nested subtype.
- Runtime output buffer annotations (`<...>`, `[DM]`, `[EZD]`, subtype tags) provide useful validation clues.
