# Research: sources/llvm-project/lldb/scripts/analyze-project-deps.py

## Purpose
This script analyzes LLDB `#include` dependencies between source/include subprojects. It prints dependency edges and can optionally discover dependency cycles and summarize cycle islands.

## Important APIs/data structures
Global `src_map` maps a normalized subproject path to a dictionary of dependency paths and counts. `include_regex` recognizes quoted includes under `lldb`, `Plugins`, or `clang`. Helpers include `normalize_host`, `scan_deps`, `is_sublist`, `is_existing_cycle`, `expand`, and `iter_cycles`.

## Control flow
At startup, argparse reads `--show-counts` and `--discover-cycles`. The script walks `include` and `source` under `lldb_root`, scans eligible `.h`, `.cpp`, and `.mm` files, and fills `src_map`. It prints sorted dependencies for each source node. If cycle discovery is enabled, it performs breadth-first expansion over dependency paths, records minimized cycles, prints cycle details, computes incoming/outgoing counts, and groups overlapping cycles into islands.

## Dependencies
It imports `lldb_root` from `use_lldb_suite.py`, so it depends on the LLDB source-root discovery mechanism in that file. Other dependencies are standard modules: `argparse`, `itertools`, `os`, `re`, `sys`, and `collections.defaultdict`.

## Integration points
The script is a developer-analysis tool for LLDB source organization. It integrates with the repository layout by assuming `source` and `include` subdirectories under `lldb_root` and with include naming conventions in LLDB and plugin headers.

## Risks
Cycle discovery is explicitly slow and can grow quickly with graph size. The include regex only handles a subset of include forms, so system includes, angle-bracket LLDB includes, generated headers, and unusual formatting may be missed. `is_existing_cycle` uses sublist checks over rotations and may suppress paths that are not semantically identical in more complex graph cases.

## Test/build signals
Primary signals are successful execution and plausible printed dependency graphs. With `--show-counts`, counts should match include occurrences; with `--discover-cycles`, cycle output and island summaries should complete without division by zero or runaway memory growth.
