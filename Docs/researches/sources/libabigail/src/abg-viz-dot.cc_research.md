# Research: sources/libabigail/src/abg-viz-dot.cc

Source group: `group-004740-73757cab160a`
Grouped report: `Docs/researches/groups/group-004740-73757cab160a_research.md`

## `sources/libabigail/src/abg-viz-dot.cc`
Purpose: implements Graphviz DOT emission for visualization nodes and edges.

Important symbols/configuration: `parent_sty`, `child_sty`, static `node_base::_M_count_total`, and methods `dot::write`, `start_element`, `finish_element`, `add_title`, `add_node`, `add_edge`, `add_parent`, `add_child_to_node`. Output is written to `<title>.gv` with hard-coded node/edge defaults using `FreeSans` and record-shaped nodes.

Dependencies: uses the common `string_replace` helper and visualization model types from `abg-viz-dot.h` / shared headers.

Integration role: this is one concrete serializer for whatever node hierarchy the visualization API builds. It translates internal node geometry/id fields (`_M_count`, `_M_id`, `_M_x_space`, `_M_y_space`) into DOT syntax.

Risks: output filename is derived directly from `_M_title`; invalid or hostile titles could create bad paths. The `try/catch` rethrows by value with `throw e;`, which slices derived exceptions. Styling/layout is mostly hard-coded and may be difficult to tune without editing source.

Study notes: the file is straightforward template-style emission code. Focus on how `node_base` fields map to DOT labels and dimensions, and note that deduplication is not handled in `add_child_to_node`.
