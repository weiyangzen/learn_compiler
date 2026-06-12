# Research: sources/linux/fs/isofs/util.c

## Purpose
This file provides ISO9660/Rock Ridge date conversion into kernel `timespec64` values.

## Important APIs and Data Structures
The public function is `iso_date(u8 *p, int flags)`. Flags from `isofs.h` select long-form Rock Ridge timestamps (`ISO_DATE_LONG_FORM`) and High Sierra timestamps without timezone bytes (`ISO_DATE_HIGH_SIERRA`).

## Control Flow
For long-form timestamps, the function parses ASCII decimal year/month/day/hour/minute/second/hundredths and timezone from a 17-byte field. For short-form timestamps, it reads binary year offset from 1900, month, day, time, and optionally timezone. It converts to seconds with `mktime64`, sign-extends the timezone byte, and subtracts the timezone offset only when it falls within the expected +/-13 hour range.

## Dependencies
Dependencies are `linux/time.h`, `isofs.h`, `mktime64`, and `struct timespec64`.

## Integration Points
`inode.c` uses `iso_date` for ISO directory record timestamps. `rock.c` uses it for Rock Ridge `TF` timestamps.

## Risks
On-disk timezones are known to be unreliable, so the sanity check avoids extreme shifts. Long-form parsing assumes digit-like bytes in valid media; malformed date fields can still produce odd but bounded timestamps.

## Test and Build Signals
Tests should cover short ISO dates, High Sierra dates, long Rock Ridge dates, negative timezone offsets, out-of-range timezone offsets, and pre-1900 handling.
