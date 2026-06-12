# Research: sources/linux/include/uapi/linux/raid/md_p.h

## Purpose
Defines the persistent on-disk metadata layouts for Linux MD RAID superblocks, RAID5 logs, and partial parity logs.

## Important APIs/Data Structures
Key structures include legacy `mdp_disk_t` and `mdp_super_t`, version-1 `struct mdp_superblock_1`, RAID5 journal payload headers and meta blocks, and PPL header/entry structures. Important constants cover superblock placement, magic values, disk state/role bits, feature flags, event helpers, log versions, and header sizing.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 0 ioctl-style command encodings. Representative structs: `mdp_device_descriptor_s`, `mdp_superblock_s`, `mdp_superblock_1`, `r5l_payload_header`, `r5l_payload_data_parity`, `r5l_payload_flush`, `r5l_meta_block`, `ppl_header_entry`, `ppl_header`. Representative enums: `r5l_payload_type`, `r5l_payload_data_parity_flag`, `r5l_payload_flush_flag`. Representative macros: `_MD_P_H`, `MD_RESERVED_BYTES`, `MD_RESERVED_SECTORS`, `MD_NEW_SIZE_SECTORS`, `MD_SB_BYTES`, `MD_SB_WORDS`, `MD_SB_SECTORS`, `MD_SB_GENERIC_OFFSET`, `MD_SB_PERSONALITY_OFFSET`, `MD_SB_DISKS_OFFSET`, `MD_SB_DESCRIPTOR_OFFSET`, `MD_SB_GENERIC_CONSTANT_WORDS`, `MD_SB_GENERIC_STATE_WORDS`, `MD_SB_GENERIC_WORDS`, `MD_SB_PERSONALITY_WORDS`, `MD_SB_DESCRIPTOR_WORDS`.

## Control Flow
MD code scans component devices, locates and validates superblocks, interprets disk roles and feature flags, tracks event counters and reshape/recovery state, and uses R5/PPL log structures to recover parity-protected arrays after failures.

## Dependencies
Includes `linux/types.h` and `asm/byteorder.h`; the legacy superblock has host-endian event-field ordering while version-1 fields are explicitly little-endian. Direct includes: `linux/types.h`, `asm/byteorder.h`. Include guard: `_MD_P_H`.

## Integration Points
Used by the MD kernel driver, mdadm-compatible metadata tooling, array assembly, reshape/recovery, clustered MD, write-intent bitmap, RAID5 journal, and PPL recovery paths.

## Risks
This is persistent storage metadata. Endianness, exact offsets, reserved space, feature-bit interpretation, and flexible log payload sizing are critical. Any layout drift can make arrays unassemblable or corrupt recovery.

## Test/Build Signals
Signals include mdadm compatibility, structure-size/layout checks, array create/assemble tests for v0.90 and v1 metadata, endian coverage, reshape/recovery tests, RAID5 journal replay, and PPL recovery tests.
