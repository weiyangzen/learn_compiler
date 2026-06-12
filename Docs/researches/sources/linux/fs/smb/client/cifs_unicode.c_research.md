# Research: sources/linux/fs/smb/client/cifs_unicode.c

## Purpose
This file implements CIFS string conversion between local kernel codepages and little-endian UTF-16 used on the SMB wire. It also handles SFU and SFM remapping of characters that are illegal or special in SMB/NTFS pathnames.

## Important APIs/Data Structures
- `cifs_from_utf16` converts UTF-16LE wire strings to a local codepage with optional remapping.
- `cifs_strtoUTF16` converts local strings to UTF-16LE without special remapping.
- `cifs_utf16_bytes` estimates converted local byte length for UTF-16LE input.
- `cifs_strndup_from_utf16` allocates and converts server strings.
- `cifsConvertToUTF16` converts path strings to UTF-16LE with optional SFU/SFM remapping.
- `cifs_strndup_to_utf16` allocates converted UTF-16LE strings and returns byte length.
- Internal helpers map SFU and SFM characters in both directions.

## Control Flow
Inbound conversion walks 16-bit little-endian words up to a byte limit or NUL. `cifs_mapchar` first checks SFM/SFU remap ranges, then uses the target NLS table's `uni2char`; for UTF-8 it attempts surrogate-pair and IVS conversion with `utf16s_to_utf8s`; unknown characters become `?`. `cifs_from_utf16` protects the output buffer by calculating a safe threshold near the terminator and null-terminates with the codepage-specific NUL size.

Outbound conversion uses a fast UTF-8 to UTF-16 path in `cifs_strtoUTF16` when possible, otherwise falls back to `char2uni`. `cifsConvertToUTF16` optionally remaps reserved characters through SFU or SFM. SFM also remaps trailing spaces and periods at path-component ends while preserving special `.` and `..` components for symlink correctness. UTF-8 surrogate-pair handling can emit multiple UTF-16 words.

## Dependencies
The file depends on NLS tables, UCS2/UTF-16 utilities, unaligned endian accessors, CIFS mount flags, reserved-character constants, slab allocation, and CIFS debug logging.

## Integration Points
Path building, directory reading, server string parsing, mount options, and cached directory opening depend on these conversion helpers. `cifs_unicode.h` selects remap mode from `CIFS_MOUNT_MAP_SFM_CHR` and `CIFS_MOUNT_MAP_SPECIAL_CHR`.

## Risks
String length units vary between bytes, UTF-16 words, local characters, and output bytes. Incorrect bounds can truncate paths or overflow buffers. Slash/backslash remapping is intentionally unsupported because path builders use separators. The outbound `cifsConvertToUTF16` allocates a small surrogate buffer and falls back to `?` on conversion failure. SFM trailing period/space handling must not break `.` or `..` symlink targets.

## Test/Build Signals
Runtime coverage should include ASCII, non-ASCII local codepages, UTF-8 surrogate pairs, invalid byte sequences, SFU reserved characters, SFM reserved characters, trailing spaces/periods, `.` and `..` path components, max-length truncation, and null termination. Build coverage follows `CONFIG_CIFS` and NLS/UCS2 utility selection.
