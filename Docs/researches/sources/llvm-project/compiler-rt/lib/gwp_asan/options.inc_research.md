# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/options.inc

## Purpose
This include file is the single macro table for GWP-ASan runtime options and their default values/descriptions.

## Important APIs/Data Structures
Entries are emitted through `GWP_ASAN_OPTION(Type, Name, DefaultValue, Description)`. The table defines fields such as allocator enablement, sampling rate, max simultaneous allocations, signal-handler behavior, right alignment, recoverability, fork handlers, and help.

## Control Flow
There is no standalone control flow. `options.h` expands the file to define `Options` members and defaults; `optional/options_parser.cpp` expands it to register parser metadata.

## Dependencies
It depends on includers defining `GWP_ASAN_OPTION` with the desired expansion.

## Integration Points
Allocator initialization, optional parser registration, help output, and tests all depend on this shared option list.

## Risks
Adding a new option requires choosing a supported type and ensuring both `Options::setDefaults()` and `OptionParser` can handle it. Defaults affect runtime behavior before environment overrides.

## Test/Build Signals
Compilation validates macro expansion. `tests/options.cpp` should cover parsing and default initialization semantics for key options.
