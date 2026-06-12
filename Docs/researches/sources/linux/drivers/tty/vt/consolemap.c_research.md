# Research: sources/linux/drivers/tty/vt/consolemap.c

## Purpose
`consolemap.c` manages virtual-console character translation between 8-bit input maps, Unicode values, and font glyph positions. It provides built-in Latin-1, VT100 graphics, IBM PC, and user translation maps; maintains per-console Unicode-to-glyph dictionaries; supports user ioctls for translation and unimap changes; and builds inverse mappings for copy/paste and Unicode output fallback.

## Important APIs/data structures
Important APIs include `set_translate()`, `inverse_translate()`, `con_set_trans_old()`, `con_get_trans_old()`, `con_set_trans_new()`, `con_get_trans_new()`, `con_free_unimap()`, `con_clear_unimap()`, `con_set_unimap()`, `con_set_default_unimap()`, `con_copy_unimap()`, `con_get_unimap()`, `conv_8bit_to_uni()`, `conv_uni_to_8bit()`, `conv_uni_to_pc()`, and `console_map_init()`.

Key data structures are `translations[][E_TABSZ]`, `inv_translate[MAX_NR_CONSOLES]`, `struct uni_pagedict`, `dflt`, generated `dfont_unicount[]` and `dfont_unitable[]`, and the paged Unicode table layout defined by `UNI_DIRS`, `UNI_DIR_ROWS`, `UNI_ROW_GLYPHS`, and the `UNI_*` bit macros.

## Control flow
Translation selection stores the active inverse map per console and returns the selected 256-entry translation table. Inverse translation checks the console's `uni_pagedict`, optionally uses `inverse_trans_unicode`, or falls back to the inverse table for the active map.

User translation-table setters copy user data outside the console lock, then update `translations[USER_MAP]` under `console_lock` and refresh inverse user maps. Unimap management uses a sparse three-level table: `con_insert_unipair()` allocates directories and rows on demand and maps a Unicode value to a glyph. `con_set_unimap()` copies the user pair list, unshares shared dictionaries if needed, inserts entries, attempts to merge identical dictionaries with other consoles, and rebuilds inverse maps.

`con_set_default_unimap()` loads the generated default font map into the current console, reuses the global default dictionary when available, and exports that default for other consoles. `conv_uni_to_pc()` resolves a Unicode code point to a glyph, handling control characters, direct font mappings in the Unicode private range, missing dictionaries, and unsupported values.

## Dependencies
The file depends on VT console state, `console_lock`, user-copy helpers, generated default font tables from `conmakehash`, kernel allocation APIs, bitfield helpers, and constants from console and VT headers.

## Integration points
VT ioctls call the `con_*` translation and unimap functions. Keyboard code uses `conv_8bit_to_uni()` and `conv_uni_to_8bit()`. VT rendering and selection paths use `conv_uni_to_pc()` and `inverse_translate()`. `console_map_init()` is called during console setup after memory allocation is available.

## Risks
User-copy must stay outside `console_lock` to avoid lock cycles with page faults. Shared `uni_pagedict` refcounts and `dflt` reuse must be correct to avoid leaks or freeing maps used by other consoles. Inverse mappings are best effort because font mappings are not one-to-one. Only 16-bit Unicode values are supported in `conv_uni_to_pc()`. Large or malformed user unimaps can partially update state while returning an error.

## Test/build signals
Build with `CONFIG_CONSOLE_TRANSLATIONS`. Runtime signals include loading default maps at console init, `PIO_UNIMAP` and translation-table ioctls, copying maps between VCs, switching translation maps, copy/paste inverse translation, direct-font private Unicode mapping, and user-map updates without lockdep reports.
