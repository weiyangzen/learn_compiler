# Research: sources/linux/fs/udf/lowlevel.c

## Purpose
`lowlevel.c` provides low-level block-device queries for UDF, especially optical-media session and last-written-block discovery. These helpers support mount-time volume discovery and media-bound calculations.

## Important APIs/Data Structures
- Public APIs: `udf_get_last_session` and `udf_get_last_block`.
- Kernel/device data structures: `struct cdrom_device_info`, `struct cdrom_multisession`, `struct super_block`, and the backing block device/disk.
- External helpers: `disk_to_cdi`, `cdrom_multisession`, `cdrom_get_last_written`, and `sb_bdev_nr_blocks`.

## Control Flow
`udf_get_last_session` maps the mounted block device to a CD-ROM device. If multisession support is unavailable, it returns zero. Otherwise it asks the CD-ROM layer for multisession info in LBA format and returns the LBA only when the XA flag indicates a valid address.

`udf_get_last_block` first tries the CD-ROM last-written-block query. If that is unavailable, fails, or returns zero, it falls back to the block device size. It returns the final valid block number as `lblock - 1`, with zero used for unsupported or overflow cases.

## Dependencies
The file depends on `udfdecl.h`, `udf_sb.h`, Linux block-device and CD-ROM APIs, and user-access header inclusion inherited from low-level device interfaces.

## Integration Points
- Mount and volume recognition code outside this subset uses these helpers to locate the last session and bound descriptor searches.
- UDF superblock/partition logic consumes the returned block numbers to find volume descriptors on optical or block media.

## Risks
- Non-CD block devices rely on the fallback size path; overflow beyond `udf_pblk_t` returns zero and can alter mount probing.
- Some CD-ROM devices may not support multisession or last-written queries; callers must treat zero as fallback/default rather than a hard error.
- Returning `lblock - 1` assumes `lblock` is a count or one-past-last position after fallback; changing CD-ROM API interpretation would affect bounds.

## Test/Build Signals
- Tests should cover optical devices with and without XA multisession, devices without CD-ROM support, zero/failed `cdrom_get_last_written`, and large devices that exceed `udf_pblk_t`.
- Build signals require block-device and CD-ROM APIs under `CONFIG_UDF_FS`.
