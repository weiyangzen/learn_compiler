# Research: sources/linux/drivers/mtd/ubi/upd.c

## Purpose

`upd.c` implements whole-volume update and atomic LEB change operations. It uses an on-flash update marker in the volume table to make interrupted updates detectable after reboot, and it buffers incoming user data until it can write complete or final logical eraseblocks through EBA.

## Important APIs And Data Structures

- `ubi_start_update()` begins a volume update, allocates `vol->upd_buf`, sets the volume table update marker, unmaps existing LEBs, flushes erases, and initializes update counters.
- `ubi_more_update_data()` accepts user-space data chunks for the in-progress volume update.
- `ubi_start_leb_change()` starts an atomic change for one LEB, allocating a suitably aligned buffer unless the requested byte count is zero.
- `ubi_more_leb_change_data()` accepts user data for the in-progress atomic LEB change.
- Internal `set_update_marker()` and `clear_update_marker()` update both `ubi->vtbl` and `vol->upd_marker` through `ubi_change_vtbl_record()`.
- Internal `write_leb()` chooses dynamic vs static write behavior.

## Control Flow

Volume update starts by setting `vol->updating`, allocating an update buffer, setting the on-flash update marker, unmapping all reserved LEBs, and flushing WL erase work. A zero-byte update immediately clears the marker, frees the buffer, and leaves the volume empty.

`ubi_more_update_data()` computes the current LEB and offset from `vol->upd_received`, clips the accepted count to `vol->upd_bytes`, copies data from userspace into `vol->upd_buf`, and flushes each LEB when it is full or when the total update ends. For dynamic volumes, `write_leb()` pads to min-I/O size, trims trailing `0xFF`, and skips all-erased LEBs. For static volumes, it pads unused bytes with zero and uses `ubi_eba_write_leb_st()` so VID headers carry exact data size and used-LEB count.

When the expected byte count is reached, update code flushes all WL work, clears the update marker, resets `vol->updating`, frees the update buffer, and returns the number of bytes consumed in the last call. Atomic LEB change follows a simpler path: collect all requested bytes, pad with `0xFF`, trim trailing erased data, call `ubi_eba_atomic_leb_change()`, clear `vol->changing_leb`, and free the buffer.

## Dependencies

This file depends on `copy_from_user`, division helpers, `vmalloc`/`vfree`, volume table updates from `vtbl.c`, EBA unmap/write/atomic-change APIs, WL flush, `ubi_calc_data_len()`, and shared update fields in `struct ubi_volume`.

## Integration Points

Character-device ioctl/write paths initiate update or atomic LEB change and then feed data through these functions. `kapi.c` rejects most I/O while `vol->upd_marker` is set, so interrupted updates become visible as damaged volumes. `vtbl.c` persists marker changes in the duplicated layout volume. WL flush ensures erase work reaches media before markers are cleared.

## Risks

Error paths after `vol->updating` is set or `vol->upd_buf` is allocated must avoid leaking buffers or leaving inconsistent flags; this file assumes callers serialize update operations. The update marker is cleared only after all data and erase work finish, so failure semantics intentionally leave the volume marked damaged. User-copy partial failures return `-EFAULT`. Dynamic-volume trimming of trailing `0xFF` is important for future appendability but depends on correct padding and minimum-I/O alignment.

## Test/Build Signals

Tests should cover zero-byte update, multi-call update with mid-LEB boundaries, static and dynamic update behavior, interrupted update marker persistence, atomic LEB change with zero and nonzero byte counts, userspace copy failure, WL flush failure, and recovery after power-cut fault injection around volume table updates.
