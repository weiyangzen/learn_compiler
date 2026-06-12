# Research: sources/linux/drivers/tty/vt/gen_ucs_fallback_table.py

## Purpose
`gen_ucs_fallback_table.py` is a host-side generator for `ucs_fallback_table.h`. It builds compact Unicode fallback tables that map complex or unavailable BMP characters to simpler single-character display substitutes for terminal rendering.

## Important APIs/data structures
Important functions include `generate_fallback_map()`, `get_special_overrides()`, `organize_by_pages()`, `compress_ranges()`, `cp_name()`, and `generate_fallback_tables()`. Important constants and values are `DEFAULT_OUT_FILE`, `RANGE_MARKER`, `this_file`, and the discovered `unidecode_version`.

The generated C data structures are `static const struct ucs_page_desc ucs_fallback_pages[]`, `static const struct ucs_page_entry ucs_fallback_entries[]`, and `#define UCS_PAGE_ENTRY_RANGE_MARKER 0x00`.

## Control flow
`generate_fallback_map()` iterates BMP code points from `0x0080` through `0xffff`, skips unassigned characters, asks `unidecode()` for an ASCII transliteration, and stores only one-character fallbacks. It then applies manual overrides for ligatures, comparison symbols, arrows, currency, punctuation, blocks, check marks, stars, negated math symbols, and exclusions.

`organize_by_pages()` groups mappings by high byte and skips override entries with fallback value zero. `compress_ranges()` compresses runs of three or more consecutive offsets with the same fallback into a two-entry range using the marker. `generate_fallback_tables()` writes a C header with version comments, sorted page descriptors, sorted page entries, per-page comments, Unicode character names, and the range-marker definition. The `__main__` block parses `-o/--output` and writes the requested output file.

## Dependencies
The script depends on Python 3, `unicodedata`, `argparse`, `collections.defaultdict`, `pathlib`, `importlib.metadata`, and the third-party `unidecode` package. The VT Makefile invokes it only when `GENERATE_UCS_TABLES` is set, otherwise shipped generated headers are used.

## Integration points
The generated header is included by `ucs.c`, which uses the page descriptors, page entries, and range marker to produce fallback display characters. The Makefile target writes `ucs_fallback_table.h` and lists it as a dependency of `ucs.o`.

## Risks
Generator output depends on the installed Unicode database and `unidecode` version, so regenerated tables can differ across hosts. Only single-character fallbacks are emitted; multi-character transliterations are intentionally reduced or ignored. Manual overrides are policy choices and can change display semantics. Fullwidth ASCII is excluded because runtime code handles it programmatically, so generator and runtime logic must stay aligned.

## Test/build signals
Build signals include successful execution with `python3 gen_ucs_fallback_table.py -o ucs_fallback_table.h` when `unidecode` is installed. Validation should check sorted pages, correct range markers, no fallback-zero entries, stable generated comments for known overrides such as arrows and ligatures, and successful compilation of `ucs.o` with the generated header.
