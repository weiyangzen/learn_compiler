# Research: sources/linux/fs/smb/client/netmisc.c

## Purpose
This file provides network and timestamp conversion utilities for the CIFS client. It converts textual IP addresses to socket addresses, sets ports, converts between NT time and Unix time, and converts legacy DOS date/time fields to Unix time.

## Important APIs and Data Structures
- `cifs_convert_address()` parses IPv4 first, then IPv6, including numeric IPv6 scope IDs after `%`.
- `cifs_set_port()` writes a port into IPv4 or IPv6 sockaddr structures.
- `cifs_NTtimeToUnix()` converts little-endian NT time in 100 ns units since 1601-01-01 to `struct timespec64`.
- `cifs_UnixTimeToNT()` converts `struct timespec64` to NT time.
- `cnvrtDosUnixTm()` converts SMB/DOS date and time bitfields plus timezone offset to `struct timespec64`.
- `NTFS_TIME_OFFSET` and `total_days_of_prev_months[]` support timestamp math.

## Control Flow
`cifs_convert_address()` first calls the internal `cifs_inet_pton()` for IPv4. If that fails, it strips a possible `%scope` suffix from the address portion and tries IPv6. A valid scoped IPv6 address parses the suffix with `kstrtouint()` and stores it in `sin6_scope_id`.

`cifs_NTtimeToUnix()` subtracts the NTFS epoch offset and divides by 10,000,000 to split seconds and nanoseconds. It special-cases negative values because `do_div()` does not handle signed negative division directly. `cnvrtDosUnixTm()` decodes packed SMB time/date fields, clamps invalid day/month values, accounts for years since 1980, leap years, and the 2100 exception, then applies the server timezone offset.

## Dependencies
The file depends on Linux networking parsers (`in4_pton`, `in6_pton`), socket address structures, endian helpers, `do_div()`, CIFS debug logging, and SMB date/time structures from CIFS protocol headers.

## Integration Points
Address parsing is used by mount/session setup and DFS target matching. Time conversion feeds metadata conversion in `inode.c` and `readdir.c`, and Unix-to-NT conversion is used when setting file timestamps.

## Risks
- Timestamp conversion must work on 32-bit architectures, hence the explicit `do_div()` handling.
- Invalid DOS dates are logged and clamped; unusual server behavior can still produce surprising timestamps.
- IPv6 scope parsing supports numeric scope IDs only and limits the suffix length to 12 characters.
- `cifs_set_port()` silently ignores unsupported address families.

## Test and Build Signals
- Unit-style tests should cover IPv4, IPv6, IPv6 with numeric scope ID, invalid scope IDs, NT times before and after 1970, nanosecond remainder conversion, DOS invalid date clamping, leap years, and the year 2100 path.
- Build coverage should include 32-bit-compatible division paths and endian conversions.
