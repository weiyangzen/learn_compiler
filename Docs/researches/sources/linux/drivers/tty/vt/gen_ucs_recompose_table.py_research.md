# Research: sources/linux/drivers/tty/vt/gen_ucs_recompose_table.py

## Purpose

`gen_ucs_recompose_table.py` generates `ucs_recompose_table.h`, a C header used by the virtual terminal Unicode path to map a base character plus combining mark into a precomposed Unicode code point. The generated table is sorted for binary search and includes min/max boundary macros so runtime recomposition can reject impossible pairs cheaply.

The default mode emits a curated set of common Latin, Greek, and Cyrillic recomposition pairs. The `--full` mode derives all simple canonical two-code-point recompositions in the Basic Multilingual Plane from Python's `unicodedata` database.

## Important APIs and Data Structures

- `COMMON_RECOMPOSITION_PAIRS`: curated tuples `(base, combining, recomposed)` used for the default compact table.
- `collect_all_recomposition_pairs()`: scans BMP code points, reads canonical decompositions, and returns sorted recomposition tuples.
- `validate_common_pairs(full_list)`: confirms the curated default table remains consistent with the full Unicode-derived data.
- `generate_recomposition_table(use_full_list=False, out_file=DEFAULT_OUT_FILE)`: top-level generator that writes the C table and boundary macros.
- Command-line interface:
  - `--full`: use the full generated recomposition set instead of the curated common set.
  - `-o/--output`: choose the output header path.

The generated header defines `static const struct ucs_recomposition ucs_recomposition_table[]` plus `UCS_RECOMPOSE_MIN_BASE`, `UCS_RECOMPOSE_MAX_BASE`, `UCS_RECOMPOSE_MIN_MARK`, and `UCS_RECOMPOSE_MAX_MARK`. The struct itself is defined by `ucs.c`, so this script assumes the includer provides `struct ucs_recomposition`.

## Control Flow

Execution starts in the `__main__` argument parser. It passes the parsed `--full` and output path to `generate_recomposition_table()`.

`generate_recomposition_table()` always builds the full BMP-derived recomposition list first. In default mode it validates that every curated common pair exists and matches the full data, then sorts and emits only the curated list. In `--full` mode it emits the full list and uses the curated list only for the generated help text describing the alternate mode.

The full-list collector loops across `0x0000..0xFFFF`, skips unnamed/unassigned characters, ignores compatibility decompositions containing angle-bracket tags, accepts only decompositions with exactly two code points, and stores `(base, combining) -> recomposed` mappings. It then converts the map to sorted tuples.

Header writing is linear: prologue with provenance and Unicode version, table rows with Unicode name comments when available, then boundary macros derived from the emitted rows.

## Dependencies

- Python standard library only: `unicodedata`, `sys`, `argparse`, `textwrap`, and `pathlib`.
- Runtime Unicode data comes from the Python interpreter's bundled `unicodedata` version, which is embedded into the generated header comment.
- The generated file is consumed by `sources/linux/drivers/tty/vt/ucs.c`, which defines `struct ucs_recomposition` and performs the binary search.

## Integration Points

- Output file default: `ucs_recompose_table.h`.
- `ucs.c` includes the generated header after declaring `struct ucs_recomposition`.
- `ucs_recompose()` in `ucs.c` depends on the table being sorted by base then mark and on the boundary macros being present.
- `vt.c` uses `ucs_recompose()` when processing zero-width combining marks in the console write path.

## Risks

- The output depends on the Python `unicodedata` version; regenerating with a different Python version can legitimately change the header.
- The default common table is manually curated. Validation catches missing or changed Unicode-derived entries, but it does not prove the set is complete for user expectations.
- `generate_recomposition_table()` assumes the selected list is non-empty because it calls `min()` and `max()` over emitted tuples.
- Full mode is restricted to BMP values because the runtime struct stores `u16` fields. Non-BMP recomposition pairs are intentionally excluded.
- The script imports `sys` but does not use it, which is harmless but suggests no custom exit handling around validation errors.

## Test and Build Signals

- Basic generation: `python3 sources/linux/drivers/tty/vt/gen_ucs_recompose_table.py -o /tmp/ucs_recompose_table.h`.
- Full generation: `python3 sources/linux/drivers/tty/vt/gen_ucs_recompose_table.py --full -o /tmp/ucs_recompose_table.h`.
- A useful content check is that the generated header contains `ucs_recomposition_table[]` and all four `UCS_RECOMPOSE_*` macros.
- Kernel build signal: `ucs.c` must compile after including the generated header, and `ucs_recompose()` binary search behavior depends on sorted output.
