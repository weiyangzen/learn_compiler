# Research: sources/gcc/libstdc++-v3/src/c++98/Makefile.in

## Purpose
This is the generated build file for libstdc++’s C++98 runtime subtree. It expands the large declarative source list and special rules from `Makefile.am` into concrete object variables, configure substitutions, and executable make logic.

## Important APIs/Data Structures
- `am__objects_*` variables show how Automake explodes the source set into ordinary objects, dual-ABI objects, host locale objects, extern-template objects, and parallel-mode objects.
- `libc__98convenience_la_OBJECTS` is the final object membership for the convenience archive.
- `CXXCOMPILE`, `LTCXXCOMPILE`, and `CXXLINK` are the effective compile/link command templates used by the build.
- The extensive configure-substitution block captures platform feature detection and selected backend source filenames.

## Control Flow
- Standard Automake scaffolding handles object compilation, dependency management, and install-time metadata.
- Generated rules preserve the special cases from `Makefile.am`, including symlinked locale backend sources, dual-ABI flags, deprecated-header builds, and parallel-mode compilation.
- Actual execution funnels a very large source set into `libc++98convenience.la`, which the parent build later consumes.

## Dependencies
- Generated from `Makefile.am` plus the listed `configure.ac`, `aclocal.m4`, and auxiliary macro files.
- Depends heavily on configure results to decide which host locale source names, compiler flags, and feature switches are materialized.

## Integration Points
- This file is the effective build contract for the classic libstdc++ runtime surface.
- Its object list is a practical map of which C++98-era runtime objects are still shipped and linked together in this snapshot.

## Risks
- Direct edits are unstable because regeneration overwrites them.
- The generated object layering is dense enough that source-list drift or configure mismatches can be hard to spot without comparing back to `Makefile.am`.
- Dual-ABI expansion in generated object variables is especially easy to misread during debugging.

## Test/Build Signals
- The object list includes both legacy compatibility sources and core runtime sources, which signals this subtree is both functional and ABI-preserving.
- The presence of many host-substituted filenames is a clear hint that cross-platform build testing is necessary here.
