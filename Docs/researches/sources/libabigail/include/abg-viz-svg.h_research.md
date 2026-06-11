# Research: sources/libabigail/include/abg-viz-svg.h

Source group: `group-004733-3ab3865ca954`
Grouped report: `Docs/researches/groups/group-004733-3ab3865ca954_research.md`

## `sources/libabigail/include/abg-viz-svg.h`
Purpose: declares an SVG renderer for class layout / size / alignment visualization.

Important symbols/configuration:
- `row` models one rendered layout row with identifier, style, offset, size, and alignment.
- Exported row styles: `primary_row_sty`, `base_row_sty`, `member_row_sty`, `implementation_row_sty`.
- `svg` owns title, canvas, typography, coordinate/spacing state, and an output buffer.
- Methods structure the output lifecycle: `start_element`, `finish_element`, `add_title`, `add_y_row`, `add_y_lines`, `add_y_label`, `write`, with convenience `start()` and `finish()`.

Dependencies:
- Includes `abg-viz-common.h`.

Integration role:
- This is the layout-oriented visualization backend, complementary to the relationship-oriented DOT backend.
- The constructor defaults to `ansi_letter_canvas` and `arial_typo`, so callers can produce output with minimal configuration.

Risks:
- Coordinate storage also uses `units_type` (`unsigned short`), which can constrain precision or larger diagrams.
- `write()` destination is not visible here, so output side effects need inspection.
- The renderer encodes layout semantics in simple scalar fields; richer ABI layout concepts like holes/padding rely entirely on calling code discipline.

Study notes:
- The three-column `_M_x_size = 3` matches the comment: offset, size, align.
- Read implementation to see whether `_M_y_size` is derived from rows added or needs explicit maintenance.
