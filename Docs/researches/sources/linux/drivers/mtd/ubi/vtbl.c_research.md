# Research: sources/linux/drivers/mtd/ubi/vtbl.c

## Purpose

`vtbl.c` owns UBI's on-flash volume table stored in the internal duplicated layout volume. It validates volume table records, updates records atomically through EBA, reads and repairs layout volume copies at attach time, creates an empty layout volume on empty media, initializes in-memory volume objects from records, and checks attach information against the table.

## Important APIs And Data Structures

- `ubi_change_vtbl_record()` updates one record in `ubi->vtbl`, computes record CRC, and writes both layout-volume LEBs.
- `ubi_vtbl_rename_volumes()` batches rename/remove record edits and writes the layout volume once.
- `ubi_read_volume_table()` is the attach-time entry point for reading, repairing, or creating the volume table and initializing volumes.
- Internal `vtbl_check()` validates every `struct ubi_vtbl_record` for CRC and semantic consistency.
- Internal `process_lvol()` reads the two layout-volume copies and repairs one copy from the other when possible.
- Internal `create_empty_lvol()` and `create_vtbl()` build layout volume contents and write VID/data for each copy.
- Internal `init_volumes()` creates `struct ubi_volume` objects from records, including the internal layout volume.

## Control Flow

Record update flow copies either an empty record or a CRC-filled caller record into `ubi->vtbl`, then calls `ubi_update_layout_vol()` to atomically replace both layout-volume LEBs via `ubi_eba_atomic_leb_change()`.

Attach flow starts in `ubi_read_volume_table()`: compute `vtbl_slots` from LEB size capped by `UBI_MAX_VOLUMES`, compute aligned `vtbl_size`, then find the layout volume in attach info. Empty flash gets a freshly created empty layout volume; non-empty flash without layout volume is rejected. Existing layout volume data is processed by reading both LEBs, validating copy 0 first, using copy 0 as newer if both valid but different, or restoring copy 0 from copy 1 if copy 0 is corrupt and copy 1 is valid.

After a table is available, `init_volumes()` builds user volume objects from non-empty records, handles skip-CRC and auto-resize flags, initializes fastmap checkmaps, derives dynamic/static size state, creates the internal layout volume object, and reserves PEB accounting. `check_attaching_info()` then removes stale attach volumes absent from the table and verifies present attach volumes match table properties.

## Dependencies

This file depends on CRC32, EBA atomic LEB change and data writes, attach helpers (`ubi_early_get_peb`, `ubi_add_to_av`, `ubi_find_av`, `ubi_remove_av`, `ubi_free_aeb`), I/O VID/data helpers, fastmap checkmap initialization, volume/free cleanup helpers, and media constants from `ubi-media.h`.

## Integration Points

`vmt.c` calls record update functions for create/remove/resize/rename. `upd.c` uses `ubi_change_vtbl_record()` to set and clear update markers. Attach/build calls `ubi_read_volume_table()` before adding devices. EBA provides the atomic writes that make table updates robust across power cuts. The internal layout volume created here occupies `UBI_LAYOUT_VOLUME_ID` in the volume array through `vol_id2idx()`.

## Risks

Volume table CRC mismatch and semantic inconsistency have different return meanings in `vtbl_check()`; attach recovery must preserve this distinction. The two-copy repair policy assumes LEB 0 is newer when both copies are valid but differ. Static volume data-size absence in the table creates ambiguity when no LEBs are found; the code currently treats such static volumes as empty with a FIXME. Auto-resize must be unique, and duplicate names are rejected at table validation.

## Test/Build Signals

Tests should cover empty-media layout creation, recovery from one corrupt layout copy, rejection when both copies are corrupt, duplicate name rejection, update-marker persistence, auto-resize flag uniqueness, stale volume cleanup after interrupted removal, and attach consistency checks for volume type, data pad, used EBs, and highest LEB. Build signals include references from volume management and update code.
