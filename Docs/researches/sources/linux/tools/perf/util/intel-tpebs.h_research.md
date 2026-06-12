# Research: sources/linux/tools/perf/util/intel-tpebs.h

## Purpose
Declares the public TPEBS mode and evsel hooks used by perf stat/counting paths.

## Important APIs/Data Structures
Defines `enum tpebs_mode` with `MIN`, `MAX`, `LAST`, and `MEAN`, plus globals `tpebs_recording` and `tpebs_mode`. Declares `evsel__tpebs_open()`, `evsel__tpebs_close()`, and `evsel__tpebs_read()`.

## Control Flow
Callers enable global recording and choose a mode, then route retire-latency evsels through open/read/close. The implementation in `intel-tpebs.c` handles helper process setup and count materialization.

## Dependencies
Depends only on forward declarations for `struct evlist` and `struct evsel`; implementation dependencies stay in the C file.

## Integration Points
Included by evsel/stat code that needs TPEBS lifecycle hooks without knowing helper process details.

## Risks
Global mode variables mean the feature is process-wide, not per evlist. Callers must only invoke these hooks for compatible retire-latency evsels and must preserve open/close symmetry.

## Test/Build Signals
Compile signals are references resolving from evsel/stat code. Runtime signals are nonzero measured retirement-latency counts when `tpebs_recording` is enabled and graceful no-op behavior when disabled.
