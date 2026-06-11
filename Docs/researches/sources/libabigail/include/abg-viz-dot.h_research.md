# Research: sources/libabigail/include/abg-viz-dot.h

Source group: `group-004733-3ab3865ca954`
Grouped report: `Docs/researches/groups/group-004733-3ab3865ca954_research.md`

## `sources/libabigail/include/abg-viz-dot.h`
Purpose: declares a DOT-format renderer for class inheritance-like graphs.

Important symbols/configuration:
- `node_base` models graph nodes with an `id`, serial count, parent/child type tag, spacing, and style reference.
- `parent_node` and `child_node` are thin typed wrappers using exported styles `parent_sty` and `child_sty`.
- `dot` owns a title and output buffer, and exposes methods to start/finish the graph, add title/nodes/edges, and write output.

Dependencies:
- Includes `abg-viz-common.h` for `style`, `units_type`, and shared visualization helpers.

Integration role:
- Provides one visualization backend for ABI/IR relationships, apparently focused on inheritance graphs rather than layout.
- The internal `ostringstream` indicates buffered generation followed by explicit emission in `write()`.

Risks:
- `node_base::_M_count_total` is mutable global state; unless defined/guarded carefully, it may be non-thread-safe and may leak numbering across graphs.
- `dot::write()` has no explicit output target in the interface, so behavior depends on implementation choices not visible here.
- The API is not obviously const-correct; `empty()` is non-const.

Study notes:
- Focus on how `add_node` and `add_edge` serialize identifiers and style strings.
- The comments say “single class inheritance,” so verify whether multiple inheritance or broader graphs are actually supported in implementation.
