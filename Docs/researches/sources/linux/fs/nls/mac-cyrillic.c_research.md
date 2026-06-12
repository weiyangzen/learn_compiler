# Research: sources/linux/fs/nls/mac-cyrillic.c

## Purpose
This file implements the `maccyrillic` NLS codepage module. It converts between Mac Cyrillic single-byte filenames and Unicode for filesystems using the NLS layer.

## Important APIs and Data Structures
- `charset2uni[256]` is the forward byte-to-Unicode table and contains Cyrillic mappings in addition to ASCII and symbols.
- Reverse pages `page00`, `page01`, `page04`, `page20`, `page21`, and `page22` provide Unicode-to-byte mappings.
- `page_uni2charset[256]` chooses reverse pages by Unicode high byte.
- `charset2lower[256]` and `charset2upper[256]` provide case conversion for this codepage.
- `struct nls_table table` registers charset name `maccyrillic`.

## Control Flow
`init_nls_maccyrillic()` registers the table at module load. `uni2char()` returns `-ENAMETOOLONG` when the output buffer has no byte available, then performs exact reverse lookup and returns `-EINVAL` for unmapped Unicode values. `char2uni()` directly maps one input byte to one Unicode value and rejects zero mappings. `exit_nls_maccyrillic()` unregisters the table.

## Dependencies
The file depends on Linux module, NLS, and errno APIs. It is selected by `CONFIG_NLS_MAC_CYRILLIC` and built as `mac-cyrillic.o` by the NLS Makefile.

## Integration Points
Once registered, the `maccyrillic` table can be found by the NLS core and used by HFS-family filesystem code for filenames on Mac Cyrillic volumes. It fits the same generated-module pattern as the other Mac codepage files.

## Risks
Cyrillic case behavior depends entirely on generated `charset2lower` and `charset2upper` tables; incorrect entries can affect case-insensitive filename matching. The conversion has no fallback or transliteration. The sentinel use of zero for missing reverse mappings makes exact table generation important.

## Test/Build Signals
Build signals include compiling with `CONFIG_NLS_MAC_CYRILLIC`. Runtime signals include successful module registration, round-trip conversion for representative Cyrillic letters in Unicode page `0x04`, correct case-table behavior where the filesystem uses it, and expected `-EINVAL` for unmapped input.
