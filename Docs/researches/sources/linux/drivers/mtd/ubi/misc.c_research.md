# Research: sources/linux/drivers/mtd/ubi/misc.c

## Purpose

`misc.c` holds small utility routines shared across UBI: data-length trimming, static-volume checking, bad-eraseblock reservation accounting, byte-pattern checks, and formatted UBI logging helpers.

## Important APIs And Data Structures

- `ubi_calc_data_len()` returns the minimum-I/O-aligned length of meaningful data in a buffer by trimming trailing `0xFF` bytes.
- `ubi_check_volume()` reads a static volume and asks EBA to check per-LEB CRC data.
- `ubi_update_reserved()` and `ubi_calculate_reserved()` maintain bad-eraseblock reserve counters in `struct ubi_device`.
- `ubi_check_pattern()` tests whether an entire buffer is one byte value.
- `ubi_msg()`, `ubi_warn()`, and `ubi_err()` centralize UBI-prefixed printk output.

## Control Flow

`ubi_calc_data_len()` walks backward from the end of an aligned buffer until it finds a non-`0xFF` byte, then aligns the result to `ubi->min_io_size`. `ubi_check_volume()` returns immediately for dynamic volumes; for static volumes it allocates one `usable_leb_size` buffer, reads every used LEB via `ubi_eba_read_leb(..., check=1)`, and maps MTD ECC-style errors to a corruption result of `1`.

Bad-block reserve calculation is split: `ubi_calculate_reserved()` computes the desired reserve level from `bad_peb_limit - bad_peb_count`, and `ubi_update_reserved()` consumes available PEBs to close any gap between current and desired reserve. Logging functions collect variadic arguments into `struct va_format` and include the UBI number and call-site symbol for warnings/errors.

## Dependencies

The file depends on `ubi.h`, EBA reads, MTD ECC error predicates, Linux allocation via `vmalloc`/`vfree`, and printk formatting. It assumes callers hold `ubi->volumes_lock` where documented for reserve updates.

## Integration Points

Update code uses `ubi_calc_data_len()` to avoid writing trailing erased bytes for dynamic updates and atomic LEB changes. I/O code uses `ubi_check_pattern()` to classify erased flash and verify erase/torture results. Kernel API open logic uses `ubi_check_volume()` on first static-volume open. WL erase failure handling calls reserve accounting after bad-block retirement.

## Risks

`ubi_calc_data_len()` relies on a correctly aligned input length; callers must pad buffers before calling. `ubi_check_volume()` reads static volumes synchronously and can be expensive on large volumes. Reserve accounting silently caps at available PEBs, so depleted reserves are reported by log messages but still require higher layers to handle lower available capacity.

## Test/Build Signals

Relevant tests include static-volume CRC verification, dynamic update data trimming, all-`0xFF` pattern detection, reserve accounting when bad PEB counts cross the expected limit, and correct log prefixes for UBI device numbers. Build coverage is broad because these helpers are referenced by I/O, KAPI, update, and WL paths.
