# Research: sources/linux/fs/smb/server/misc.c

## Purpose
Implements shared ksmbd utility routines for wildcard matching, filename and stream validation, path conversion, share-name normalization, directory-name encoding, and NT/Unix time conversion.

## Important APIs/Data Structures
- `match_pattern`: case-insensitive wildcard matcher supporting `*` and `?`.
- `ksmbd_validate_filename` and `parse_stream_name`: validate file names and alternate data stream syntax.
- `convert_to_nt_pathname` and `convert_to_unix_name`: translate between share-relative Windows paths and absolute Unix paths.
- `ksmbd_conv_path_to_unix`, `ksmbd_conv_path_to_windows`, and `ksmbd_strip_last_slash`: in-place path normalization helpers.
- `ksmbd_casefold_sharename` and `ksmbd_extract_sharename`: normalize tree-connect share names, using Unicode casefolding when available and ASCII lowercasing as fallback.
- `ksmbd_convert_dir_info_name`: converts directory entry names to UTF-16 output.
- `ksmbd_NTtimeToUnix`, `ksmbd_UnixTimeToNT`, and `ksmbd_systime`: convert SMB/NT time values.

## Control Flow
Validation helpers scan input one character at a time and return negative errno on invalid characters. Path conversion first checks that the kernel path is under the share root, then strips the share prefix and converts separators. Share extraction takes the final backslash component from a tree name and casefolds it. Time conversion subtracts or adds the NTFS epoch offset and handles negative NT-to-Unix conversion specially for 32-bit division.

## Dependencies
- Linux kernel allocation, path, stat, xattr, Unicode, and time APIs.
- `misc.h` for prototypes and constants.
- `smb_common.h` for SMB constants and debug facilities.
- `connection.h`, `vfs.h`, and `mgmt/share_config.h` for share/path context.
- `smbConvertToUTF16` and local NLS tables for directory response conversion.

## Integration Points
- Tree connect uses share-name extraction/casefolding.
- Create/open and VFS paths use filename validation, stream parsing, slash conversion, and Unix path construction.
- Directory enumeration uses UTF-16 conversion for response names.
- File information responses and metadata xattrs use NT time conversion.

## Risks
- `parse_stream_name` mutates the filename buffer with `strsep`; callers must pass writable storage and handle missing stream sections carefully.
- Path prefix checks in `convert_to_nt_pathname` are security-sensitive because they guard share escape.
- Unicode casefold fallback can differ from full Unicode behavior when `CONFIG_UNICODE` or a map is unavailable.
- Directory-name conversion allocates based on `4 * name_len` capped by `PATH_MAX`; callers must free returned buffers and trust conversion lengths.

## Test/Build Signals
- Build coverage should include both `CONFIG_UNICODE` and non-Unicode configurations.
- SMB create/open tests with invalid characters, stream names, trailing slashes, and mixed path separators exercise validation.
- Tree connect tests with case variants and Unicode share names validate normalization.
- Directory listing and file-info tests expose UTF-16 and timestamp conversion regressions.
