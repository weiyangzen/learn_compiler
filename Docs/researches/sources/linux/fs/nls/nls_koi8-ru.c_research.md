# Research: sources/linux/fs/nls/nls_koi8-ru.c

## Purpose
This file implements KOI8-RU, a Belarusian-oriented variant of KOI8-U, by wrapping the `koi8-u` NLS table and overriding the few byte/Unicode differences.

## Important APIs/Data Structures
`p_nls` holds the loaded `koi8-u` table. The local `nls_table` registers `.charset = "koi8-ru"` with custom `uni2char` and `char2uni`, while upper/lower tables are copied from `koi8-u`.

## Control Flow
`init_nls_koi8_ru` loads `koi8-u`, copies its case maps, and registers `koi8-ru`. `uni2char` handles U+040E and U+045E as KOI8-RU-specific bytes, rejects U+255D and U+256C where exact mappings differ, and delegates all other characters to `koi8-u`. `char2uni` decodes the special `0xae` and `0xbe` byte forms as U+045E/U+040E and otherwise delegates to `koi8-u`. Exit unregisters and unloads `koi8-u`.

## Dependencies
This file depends on the `koi8-u` NLS module being loadable, the NLS registry, and errno values. It uses the callback contract of the wrapped table.

## Integration Points
The module appears to callers as an independent `koi8-ru` charset while sharing most KOI8-U behavior. It integrates with filesystem filename conversion through `load_nls("koi8-ru")`.

## Risks
The wrapper has a small but critical condition in `char2uni`; mistakes in the special-byte predicate would route many bytes incorrectly. Returning `0` for selected Unicode values from `uni2char` is unusual compared with negative errors and may require caller scrutiny. Registration fails if `koi8-u` is unavailable.

## Test/Build Signals
Tests should verify loading dependency behavior, special mappings for U+040E/U+045E and bytes `0xbe`/`0xae`, delegation parity with KOI8-U for ordinary bytes, and module unload cleanup.
