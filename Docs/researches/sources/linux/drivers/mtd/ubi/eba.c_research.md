# Research: sources/linux/drivers/mtd/ubi/eba.c

## Purpose
`eba.c` implements the UBI Eraseblock Association subsystem: the in-RAM mapping from logical eraseblocks (LEBs) to physical eraseblocks (PEBs), per-LEB locking, read/write/unmap/atomic-change operations, wear-leveling copy support, and EBA initialization from attach information.

## Important APIs and Data Structures
- Private `struct ubi_eba_entry` stores a mapped PEB number for one LEB; `struct ubi_eba_table` owns the array of entries for a volume.
- Table APIs include `ubi_eba_create_table()`, `ubi_eba_destroy_table()`, `ubi_eba_copy_table()`, `ubi_eba_replace_table()`, `ubi_eba_get_ldesc()`, and `ubi_eba_is_mapped()`.
- `struct ubi_ltree_entry` entries in `ubi->ltree` provide per-LEB read/write locks keyed by `(vol_id, lnum)`.
- Public I/O APIs include `ubi_eba_read_leb()`, `ubi_eba_read_leb_sg()`, `ubi_eba_write_leb()`, `ubi_eba_write_leb_st()`, `ubi_eba_atomic_leb_change()`, and `ubi_eba_unmap_leb()`.
- `ubi_eba_copy_leb()` supports wear-leveling relocation from one PEB to another.
- `self_check_eba()` compares fastmap-derived EBA state against full-scan state when fastmap checking is enabled.
- `ubi_eba_init()` builds per-volume EBA tables from `struct ubi_attach_info`.

## Control Flow
Initialization sets up the lock tree, the atomic LEB-change mutex, and the global VID sequence number. It allocates an unmapped EBA table for every present volume, then walks attach-time volume information to populate `lnum -> pnum` entries. PEBs beyond current volume reservation are moved to the erase list, which handles interrupted resize cases. Finally it reserves EBA and bad-block handling PEBs from `ubi->avail_pebs`.

LEB reads take a per-LEB read lock, resolve the mapped PEB, optionally validate fastmap-derived mappings, and return all-0xFF bytes for unmapped dynamic LEBs. Static-volume reads can force VID/data CRC verification; bitflips schedule scrubbing, ECC errors on static data can trigger a retry with CRC checking, and CRC mismatches return `-EBADMSG`.

LEB writes take a per-LEB write lock. If the LEB is already mapped, data is written in place and write failures may recover through PEB replacement on bad-block-capable media. If unmapped, the path allocates a fresh PEB through wear-leveling, writes a VID header and data with a new sequence number, updates the EBA table under fastmap protection, and retries on `-EIO` when possible.

Static writes construct static VID metadata with data size, used LEB count, and data CRC. Atomic LEB change writes a new copy with `copy_flag` and data CRC under `ubi->alc_mutex`, preserving the old mapping across unclean reboot until the new copy is valid.

Wear-leveling copy locks the target LEB with a nonblocking write lock, reads data from the source PEB, calculates the effective data length and CRC, writes a new VID header/data to the destination PEB, reads back the VID header, and updates the EBA table if the mapping still points at the source.

## Dependencies
`eba.c` depends on UBI attach data, volume objects, low-level I/O helpers for EC/VID/data reads and writes, CRC32, wear-leveling allocation/put/scrub functions, fastmap synchronization semaphores, and volume locks. It also relies on UBI media constants and compatibility flags for internal volumes.

## Integration Points
- `cdev.c`, gluebi, ubiblock, and kernel UBI APIs call the public EBA read/write/unmap operations.
- `wl.c` calls `ubi_eba_copy_leb()` during wear-leveling moves and consumes EBA mapping state.
- `fastmap.c` serializes against EBA updates through `fm_eba_sem` and uses `ubi_eba_get_ldesc()` while writing fastmaps.
- `build.c` frees EBA tables during volume/device teardown.
- Attach code supplies `struct ubi_attach_info` for `ubi_eba_init()`.

## Risks
- Correctness depends on the per-LEB lock tree; lookup, reference counts, and unlock paths must stay balanced under concurrency.
- The source shows suspicious duplicated tokens in inspected regions, including a duplicated `p = p->rb_right;`, duplicate `default:`, and an extra brace near `is_error_sane()`. These should be treated as build-review signals for this snapshot.
- Fastmap lazy mapping validation can unmap a stale entry on first read; callers above UBI must tolerate unmapped dynamic LEBs reading as 0xFF.
- Write failure recovery and read-only fallback paths are safety-critical: unexpected errors call `ubi_ro_mode()` to preserve data.
- EBA table replacement during resize is protected by `volumes_lock` in copy paths; missing that lock would risk updating an expired table.

## Test/Build Signals
- Build should compile both fastmap and non-fastmap variants because `check_mapping()` differs.
- Functional tests should cover unmapped dynamic LEB reads, static-volume CRC verification, in-place dynamic writes, first writes to unmapped LEBs, unmap plus wear-leveling flush, and atomic LEB changes across simulated power loss.
- Fault-injection tests should exercise bitflips, ECC errors, write failures, bad VID headers, and PEB recovery on bad-block-capable media.
- Concurrency tests should mix reads, writes, unmaps, resize/table replacement, and wear-leveling moves to stress the lock tree.
