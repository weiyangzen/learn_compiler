# Research: sources/linux/tools/perf/util/svghelper.h

## Purpose
Declares the public SVG helper surface used by perf visualization code.

## Important APIs/data structures
Forward declares `struct perf_env` and exposes `open_svg`, drawing helpers for upper/lower/full boxes, scheduler states, CPU boxes, process boxes, C/P states, legends, time grid, wake/interrupt markers, text, close, and `svg_build_topology_map`.

It also exports `svg_page_width`, `svg_highlight`, and `svg_highlight_name` as global tuning state.

## Control flow
The header defines no logic, but the intended lifecycle is `open_svg`, repeated drawing calls, optional legend/grid/topology calls, and `svg_close`.

## Dependencies
Includes Linux integer types and relies on `struct perf_env` from perf environment code. It is implemented by `svghelper.c`.

## Integration points
Consumers can render perf activity directly without owning SVG formatting details. Topology-aware consumers pass perf environment metadata to `svg_build_topology_map` before drawing CPU rows.

## Risks
The global variables imply process-wide mutable configuration. Callers must ensure the SVG file is open before drawing and closed after use; the implementation mostly ignores draw calls when no file is open.

## Test/build signals
Header users need Linux `u64` definitions. Compile coverage should include callers that only need declarations and callers using the exported globals.
