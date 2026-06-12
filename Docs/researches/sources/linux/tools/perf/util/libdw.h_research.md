# Research: sources/linux/tools/perf/util/libdw.h

## Purpose
Declares the optional libdw addr2line backend and stubs for non-DWARF builds.

## Important APIs/Data Structures
When `HAVE_DWARF_SUPPORT` is defined, declares `libdw__addr2line()` and `dso__free_libdw()`. Otherwise inline stubs return `-1` and no-op cleanup.

## Control Flow
Symbolization callers ask for file/line/function and optional inline-node data; cleanup paths release per-DSO libdw state when available.

## Dependencies
Depends on perf `u64`, compiler annotations, and forward declarations for DSO, symbol, and inline nodes.

## Integration Points
Acts as the feature-gated interface between generic symbol code and elfutils-backed DWARF lookup.

## Risks
Disabled stubs must be interpreted as backend unavailable, not necessarily lookup failure. The declaration must remain in sync with implementation and all callers across both build modes.

## Test/Build Signals
Build validation needs both DWARF-enabled and disabled configurations. Runtime validation checks graceful fallback without libdw and correct addr2line/inline output with libdw.
