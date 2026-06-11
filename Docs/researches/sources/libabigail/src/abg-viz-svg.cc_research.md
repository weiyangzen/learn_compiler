# Research: sources/libabigail/src/abg-viz-svg.cc

Source group: `group-004740-73757cab160a`
Grouped report: `Docs/researches/groups/group-004740-73757cab160a_research.md`

## `sources/libabigail/src/abg-viz-svg.cc`
Purpose: implements SVG emission for tabular ABI/layout visualization.

Important symbols/configuration: `svg::write`, `start_element`, `finish_element`, `add_title`, `add_y_label`, `add_y_lines`, and `add_y_row`. It uses `_M_canvas`, `_M_title`, `_M_typo`, origin/spacing members, and `row` fields like `_M_offset`, `_M_size`, `_M_align`, `_M_id`, `_M_style`.

Dependencies: depends on shared helpers from `abg-viz-common.cc` (`string_replace`, `units_to_string`, `color_to_string`, typography formatting) and types declared in `abg-viz-svg.h`.

Integration role: this is the visual backend that turns layout rows into explicit SVG XML with guides, labels, rectangles, and text. It complements the DOT backend but targets precise canvas output instead of graph layout.

Risks: like the DOT writer, filename comes from `_M_title`, and exceptions are rethrown with `throw e;` slicing type information. Rendering is string-template based with fixed coordinates and no escaping visible here, so unexpected row IDs/titles may break XML if upstream data is not sanitized elsewhere.

Study notes: the row-rendering path is the main logic. Read `add_y_row` to understand the visual model: three numeric columns (`offset`, `size`, `align`) plus a label column, with style-driven background/text colors.
