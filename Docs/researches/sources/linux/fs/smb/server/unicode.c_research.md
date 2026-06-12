# Research: sources/linux/fs/smb/server/unicode.c

## Purpose
Provides KSMBD string conversion helpers between SMB UTF-16LE wire strings and local NLS/UTF-8 strings, including SMB mapchars behavior for characters illegal in Windows path components.

## Important APIs/Data Structures
Exported APIs are `smb_strtoUTF16`, `smb_strndup_from_utf16`, `smbConvertToUTF16`, and `ksmbd_extract_sharename`. Local helpers `cifs_mapchar`, `smb_utf16_bytes`, and `smb_from_utf16` perform per-character conversion and destination sizing.

## Control Flow
UTF-16 input is walked in two-byte units with unaligned little-endian reads, converted via NLS `uni2char`, and replaced with `?` on unknown mappings. UTF-8 special paths handle surrogate pairs and variation sequences. Outbound conversion maps selected POSIX characters to private Unicode code points when mapchars is enabled, otherwise converts through `char2uni` or UTF-8-to-UTF-16 helpers.

## Dependencies
Uses Linux NLS tables, Unicode helpers, unaligned access helpers, KSMBD allocation flags, and constants from `smb_common.h`.

## Integration Points
Path, share, directory, and short-name handling use these routines to translate client wire names to local filesystem names and back.

## Risks
String conversion is length-sensitive; callers must pass correct byte or character-unit lengths. Surrogate and IVS handling is UTF-8-specific. Slash/backslash remapping is intentionally not handled because path builders use separators.

## Test/Build Signals
Tests should cover ASCII, UTF-8 multibyte, surrogate pair, invalid encoding fallback, mapchars for colon/asterisk/question/pipe/angle brackets, non-Unicode strings, and truncation near destination buffer boundaries.
