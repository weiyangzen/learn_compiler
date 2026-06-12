# Research: sources/linux/scripts/headerdep.pl

## Purpose
This Perl tool discovers include dependencies among kernel headers, detects recursive inclusion cycles, and can emit the dependency graph in GraphViz dot format.

## Important APIs/Data Structures
Options are `--all`, `--graph`, and repeated `-I` include directories. `%deps` maps a stripped header name to an array of `[line, dependency]` pairs. Main helper functions are `strip()`, `search()`, `parse_all()`, `detect_cycles()`, `print_cycle()`, `mangle()`, and `graph()`.

## Control Flow
The script parses options, appends default `include`, strips input filenames relative to include paths, recursively parses `#include <...>` dependencies into `%deps`, then either emits a dot graph or searches for cycles starting from the requested headers. Cycle detection uses queued chains and stops at the first cycle unless `--all` is set.

## Dependencies
It depends on Perl `Getopt::Long`, readable header files, and include path ordering. Graph output optionally depends on external GraphViz tools downstream.

## Integration Points
Developers can use it for header hygiene, especially when investigating recursive inclusion warnings or producing dependency visualizations.

## Risks
Only angle-bracket includes are parsed. Regex stripping of include prefixes assumes simple paths. The graph can grow large, and cycle output depends on traversal order.

## Test/Build Signals
Signals are warnings in compiler-like include-stack format for cycles, valid dot output with `--graph`, and clean exit with no output when no cycle is found.
