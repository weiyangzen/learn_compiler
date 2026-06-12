# Research: sources/linux/fs/smb/client/cifs_unicode.h

## Purpose
This header declares CIFS Unicode conversion APIs and constants for special-character remapping between local filenames and SMB UTF-16 wire strings.

## Important APIs/Data Structures
- SFM constants such as `SFM_DOUBLEQUOTE`, `SFM_ASTERISK`, `SFM_QUESTION`, `SFM_COLON`, `SFM_GRTRTHAN`, `SFM_LESSTHAN`, `SFM_PIPE`, `SFM_SLASH`, `SFM_SPACE`, and `SFM_PERIOD`.
- Remap modes `NO_MAP_UNI_RSVD`, `SFM_MAP_UNI_RSVD`, and `SFU_MAP_UNI_RSVD`.
- Conversion declarations for `cifs_from_utf16`, `cifs_utf16_bytes`, `cifs_strtoUTF16`, `cifs_strndup_from_utf16`, `cifsConvertToUTF16`, and `cifs_strndup_to_utf16`.
- `cifs_toupper` declaration for Unicode case conversion.
- `cifs_remap` maps mount flags to a remap mode.

## Control Flow
The inline `cifs_remap` reads mount flags from `struct cifs_sb_info`. SFM mapping takes precedence over SFU mapping; if neither mount option is set, no reserved-character remapping is requested.

## Dependencies
The header depends on byteorder and type definitions, NLS APIs, UCS2 utility helpers, CIFS global declarations, and CIFS mount flags from the superblock state.

## Integration Points
Path conversion and directory-entry conversion code include this header to select and perform remapping. `cached_dir.c` indirectly relies on these APIs when converting cached directory open paths to UTF-16.

## Risks
Only one remapping mechanism can be active at a time; mixed remapping could make readdir output unopenable. SFM and SFU constants must match the implementation in `cifs_unicode.c` and server interoperability expectations. The declared `cifs_toupper` must be provided elsewhere in the CIFS Unicode support set.

## Test/Build Signals
Build signals include inclusion from CIFS sources with NLS/UCS2 support selected. Runtime signals include mounts with no remap, SFM remap, and SFU remap, ensuring readdir and open path conversion are consistent.
