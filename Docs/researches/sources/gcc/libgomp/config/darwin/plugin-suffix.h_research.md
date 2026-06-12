# Research: sources/gcc/libgomp/config/darwin/plugin-suffix.h

## Purpose
This header centralizes the Darwin-specific shared-library suffix pattern used when naming libgomp plugin sonames.

## Important APIs/Data Structures
It exports a single macro, `SONAME_SUFFIX(n)`, which expands to `".<n>.dylib"`.

## Control Flow
There is no runtime control flow; the macro is consumed by build or link scripts when constructing plugin filenames.

## Dependencies
It depends on the surrounding build system expecting a platform-specific `SONAME_SUFFIX` macro.

## Integration Points
This file is part of the portability layer that lets generic plugin build logic produce Darwin-correct sonames without hardcoding suffixes in multiple places.

## Risks
If Darwin naming conventions or project soname policy change, stale suffix logic here would misname plugins and break dynamic loading.

## Test/Build Signals
Signals include correctly named `.dylib` plugin artifacts on Darwin builds and successful runtime loading of those plugin files.
