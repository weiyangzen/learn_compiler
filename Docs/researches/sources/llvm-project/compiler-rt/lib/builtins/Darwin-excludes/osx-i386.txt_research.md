# Research: sources/llvm-project/compiler-rt/lib/builtins/Darwin-excludes/osx-i386.txt

## Purpose
This manifest excludes builtins from the Darwin macOS i386 slice, primarily 128-bit integer and x87 conversion helpers.

## Important APIs/Data Structures
It lists 35 symbols including `absvti2`, `addvti3`, shift/compare/count helpers for `ti`, conversion helpers involving `xf`, `multi3`, overflow helpers, and unsigned division/modulo helpers.

## Control Flow
The file has no runtime behavior. Darwin build logic consumes it to filter the macOS i386 builtins archive.

## Dependencies
It depends on Apple builtins CMake filtering and macOS i386 platform symbol availability.

## Integration Points
It is applied with the generic `osx.txt` exclusions during Apple builtins generation for the i386 macOS slice.

## Risks
i386 macOS support is legacy-sensitive. Incorrect exclusions can break older target links or conflict with symbols supplied by system libraries.

## Test/Build Signals
Building macOS i386 builtins and inspecting archive symbols should confirm the listed routines are excluded.
