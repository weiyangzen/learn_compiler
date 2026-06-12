# Research: sources/linux/drivers/tty/vt/gen_ucs_width_table.py

## Purpose

`gen_ucs_width_table.py` generates `ucs_width_table.h`, a C header containing range tables for zero-width and double-width Unicode code points. The virtual terminal Unicode path uses those tables to decide how many text columns a code point occupies, including terminal-specific emoji width policy.

The script derives most widths from Python `unicodedata`, then applies explicit overrides for zero-width format/emoji components, regional indicators, and emoji ranges that terminals typically render as double width.

## Important APIs and Data Structures

- `KNOWN_ZERO_WIDTH`: explicit zero-width code points such as zero-width space and byte order mark.
- `EMOJI_ZERO_WIDTH`: ranges for emoji modifiers/components, variation selectors, and tag characters treated as width zero.
- `REGIONAL_INDICATORS`: flag-component range forced to width one so pairs naturally occupy two cells.
- `EMOJI_RANGES`: emoji blocks forced to double width unless already zero-width.
- `create_width_tables()`: builds an internal `width_map`, applies Unicode and emoji policies, and returns optimized zero-width and double-width ranges.
- `write_tables(zero_width_ranges, double_width_ranges, out_file=DEFAULT_OUT_FILE)`: emits C arrays split into BMP `struct ucs_interval16` and non-BMP `struct ucs_interval32` ranges.

The generated header defines four arrays: `ucs_zero_width_bmp_ranges`, `ucs_zero_width_non_bmp_ranges`, `ucs_double_width_bmp_ranges`, and `ucs_double_width_non_bmp_ranges`. Their struct types are defined by `ucs.c`.

## Control Flow

The command-line parser accepts only `-o/--output`. The main block calls `create_width_tables()`, then `write_tables()`, then prints summary counts and the `unicodedata` version used.

`create_width_tables()` first seeds `width_map` with special zero-width emoji components and regional indicators. It then loops over the full Unicode range `0..0x10FFFF` in blocks, skipping already-overridden entries. Combining marks (`M*`) and format characters (`Cf`) become width zero. Characters with East Asian Width `F` or `W` become width two; all other recognized width classes become width one. Emoji ranges are then applied as width two unless an entry is already width zero.

The nested `ranges_optimize()` helper converts all code points with a target width into sorted contiguous ranges. `write_tables()` splits each range list at the BMP boundary and emits the arrays with best-effort Unicode name comments.

## Dependencies

- Python standard library only: `unicodedata`, `sys`, `argparse`, and `pathlib`.
- The generated table depends on Python's Unicode database and on the hand-maintained emoji policy ranges in the script.
- `sources/linux/drivers/tty/vt/ucs.c` includes the generated header and provides the interval structs plus lookup logic.

## Integration Points

- Output file default: `ucs_width_table.h`.
- `ucs.c` uses the generated arrays in `ucs_is_zero_width()` and `ucs_is_double_width()`.
- `vt.c` relies on those functions in `vc_process_ucs()` to handle double-width glyphs, zero-width marks, VS16, and recomposition behavior.
- The script deliberately aligns behavior with terminal display conventions rather than only raw Unicode East Asian Width values.

## Risks

- Regeneration can change output when Python's `unicodedata` database changes.
- Emoji width is policy-heavy. New emoji blocks or modifier conventions require script updates or terminals may display spacing incorrectly.
- Treating all `Cf` format characters as zero width is suitable for this non-bidirectional console path, but it is a simplification.
- The broad emoji range overrides include some blocks whose terminal rendering may vary.
- The code catches all exceptions in `get_code_point_comment()` with a bare `except`, which is acceptable for comments but can hide unexpected comment-generation issues.

## Test and Build Signals

- Basic generation: `python3 sources/linux/drivers/tty/vt/gen_ucs_width_table.py -o /tmp/ucs_width_table.h`.
- Expected run output includes counts for zero-width ranges, double-width ranges, and Unicode version.
- Header content should include all four generated range arrays and use `struct ucs_interval16`/`struct ucs_interval32`.
- Kernel build signal: `ucs.c` must compile, and runtime paths in `vt.c` should continue to handle combining marks, emoji, and wide characters without column drift.
