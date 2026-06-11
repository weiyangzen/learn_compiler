# Research: sources/libabigail/include/abg-viz-common.h

Source group: `group-004733-3ab3865ca954`
Grouped report: `Docs/researches/groups/group-004733-3ab3865ca954_research.md`

## `sources/libabigail/include/abg-viz-common.h`
Purpose: shared visualization primitives for ABI visualization backends, covering units, canvas sizes, colors, typography, and styles.

Important symbols/configuration:
- `string_replace` is a general utility likely used by renderers.
- `enum class units` plus `units_to_string` support millimeter/pixel output units.
- `canvas` describes page size; `ansi_letter_canvas` and `iso_a4_canvas` are exported presets.
- `enum class color` plus `color_to_string` define a small palette.
- `typography` encapsulates face, size, color, extra attributes, and text-anchor serialization.
- `style` bundles text color, fill color, and free-form attributes.
- Exported typography presets: `arial_typo`, `source_code_pro_typo`, `roboto_light_typo`.

Dependencies:
- Uses STL strings/streams/tuples/arrays only.

Integration role:
- Common substrate for DOT and SVG emitters; gives rendering backends shared naming and style conventions.
- The exported constants imply a library-owned default visual identity.

Risks:
- `units_type` is `unsigned short`, which may be tight for larger coordinates or scaling math.
- Style is intentionally minimal; richer outputs may end up encoding backend-specific attributes into `_M_attributes` strings.
- Font names are environment-dependent and may not be portable/render identically everywhere.

Study notes:
- This header is data-model focused. The interesting part is how the backends interpret `_M_attributes` and convert units/colors into actual markup.
- The comment about changing output via abstraction suggests the authors expect visual tuning without large caller churn.
