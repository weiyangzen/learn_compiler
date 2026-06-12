# Research: sources/linux/tools/perf/util/svghelper.c

## Purpose
Implements perf's SVG timeline writer for visualizing scheduling, CPU states, process runtime, I/O intervals, wakeups, interrupts, and CPU topology ordering. It converts nanosecond timestamps and CPU/row slots into SVG coordinates and writes the document directly to a global `FILE *`.

## Important APIs/data structures
Exports the drawing functions declared in `svghelper.h`, including `open_svg`, `svg_*box`, `svg_process`, `svg_cstate`, `svg_pstate`, wake/interrupt/text/legend helpers, `svg_time_grid`, `svg_close`, and `svg_build_topology_map`. Global configuration includes `svg_page_width`, `svg_highlight`, and `svg_highlight_name`. Internal state includes `first_time`, `last_time`, frequency bounds, `total_height`, `svgfile`, and an optional `topology_map`.

The topology code defines local `cpumask_t` and `struct topology` wrappers over Linux bitmaps, then parses `perf_env` sibling strings into core/thread sibling masks.

## Control flow
`open_svg` opens the output file, records the time bounds, adjusts page width for longer recordings, computes total height, and emits the SVG header plus embedded CSS classes. Drawing functions guard on `svgfile`, compute x coordinates with `time2pixels`, and write SVG groups, titles, descriptions, rectangles, lines, circles, or text.

CPU-oriented rendering flows through `cpu2y`, which applies `topology_map` when available. `svg_build_topology_map` allocates sibling-core and sibling-thread bitmaps, parses environment CPU maps via `perf_cpu_map__new`, initializes all output positions to `-1`, then scans core and thread topology to assign display slots.

## Dependencies
Depends on `env.h`, `perf.h`, `svghelper.h`, perf CPU map APIs, Linux bitmap/string/time helpers, stdio/stdlib/string/unistd, and `zfree`. Runtime CPU model/frequency labels read `/proc/cpuinfo` and `/sys/devices/system/cpu/cpu0/cpufreq/scaling_available_frequencies`.

## Integration points
Used by perf commands that render SVG timelines, typically sched/timechart-style views. It consumes `struct perf_env` topology metadata gathered elsewhere and expects callers to bracket output with `open_svg` and `svg_close`.

## Risks
The implementation is global-state based, so concurrent SVG generation would collide. SVG text and descriptions are written without XML escaping for arbitrary names/backtraces, which can produce invalid SVG or inject markup. `time2pixels` divides by `last_time - first_time`, so equal start/end bounds are unsafe. `normalize_height` returns `0.100` for heights at or above `0.75`, which is suspicious because it shrinks large values. `topology_map` is allocated but not freed here.

## Test/build signals
Build depends on perf's internal CPU map and bitmap helpers. Useful runtime checks are SVG generation for empty/short/long traces, names containing XML-sensitive characters, CPU topology maps with sibling strings, and traces where start/end times are close together.
