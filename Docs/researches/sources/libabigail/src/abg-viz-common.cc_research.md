# Research: sources/libabigail/src/abg-viz-common.cc

Source group: `group-004740-73757cab160a`
Grouped report: `Docs/researches/groups/group-004740-73757cab160a_research.md`

## `sources/libabigail/src/abg-viz-common.cc`
Purpose: provides shared visualization constants and helpers for SVG/DOT-style output, including canvas presets, typography/style defaults, and enum-to-string conversion.

Important symbols/configuration: `ansi_letter_canvas`, `iso_a4_canvas`, typography presets `arial_typo`, `source_code_pro_typo`, `roboto_typo`, row styles like `primary_row_sty`, `base_row_sty`, `member_row_sty`, `implementation_row_sty`, plus `string_replace`, `units_to_string`, `color_to_string`, `typography::anchor_to_string`, and `typography::to_attribute`.

Dependencies: depends on visualization type declarations from `abg-viz-svg.h` and uses exceptions for unsupported enum values.

Integration role: acts as common formatting infrastructure used by the concrete SVG and DOT emitters. String-template replacement is the main rendering primitive.

Risks: rendering relies on naive string substitution, so placeholder collisions in templates would be fragile. Unknown enum values throw `std::logic_error`, making invalid style/unit state fatal rather than recoverable.

Study notes: the file is mostly constant definitions and formatting helpers. It is best read as the shared palette/layout vocabulary for the visualization backend.
