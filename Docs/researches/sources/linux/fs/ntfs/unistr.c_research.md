# Research: sources/linux/fs/ntfs/unistr.c

## Purpose
This file implements legacy NTFS Unicode string comparison, collation, duplication, and NLS conversion. All NTFS Unicode strings handled here are little-endian UTF-16 code units.

## Important APIs/Data Structures
Important APIs include `ntfs_are_names_equal`, `ntfs_names_are_equal`, `ntfs_collate_names`, `ntfs_ucsncmp`, `ntfs_ucsncasecmp`, `ntfs_file_compare_values`, `ntfs_nlstoucs`, `ntfs_ucstonls`, and `ntfs_ucsndup`. `legal_ansi_char_array` marks invalid low ASCII characters for NTFS name collation.

## Control Flow
Name equality first checks length, then dispatches to case-sensitive or upcase-table comparison. Collation walks both names, optionally uppercases each character via the volume upcase table, rejects invalid characters in the first name, and then applies lexical ordering with length tie-breaking. NLS-to-Unicode conversion allocates either from `ntfs_name_cache` or `kvmalloc`, then uses UTF-8 conversion or `nls->char2uni`. Unicode-to-NLS conversion either uses a caller buffer or allocates one, grows allocated buffers on `-ENAMETOOLONG`, and converts through UTF-8 or `nls->uni2char`.

## Dependencies
The file includes local `ntfs.h`, which supplies NTFS constants, cache declarations, NLS state through `struct ntfs_volume`, endian helpers, logging, and file-name structures.

## Integration Points
Directory lookup, index collation, mount option display, volume label handling, and create/rename paths depend on this file for NTFS-compatible name ordering and character-set conversion. `super.c` uses `ntfs_nlstoucs` and `ntfs_ucstonls` for volume label updates and loading.

## Risks
NTFS collation depends on the correct upcase table; a mismatched table can cause lookup inconsistencies. Conversion failures return `-EILSEQ`, `-ENAMETOOLONG`, `-ENOMEM`, or `-EINVAL`, and callers must release allocated buffers using the allocation path implied by `max_name_len`. The code treats `NLS_MAX_CHARSET_SIZE` sizing carefully but still depends on NLS table behavior.

## Test/Build Signals
Tests should cover case-sensitive and insensitive comparisons, invalid reserved characters, UTF-8 and non-UTF-8 NLS mounts, maximum-length names, conversion error paths, and volume label round trips. Big-endian build coverage matters because all comparisons explicitly convert little-endian input.
